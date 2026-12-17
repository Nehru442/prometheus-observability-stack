# Robot Shop on AWS EKS with Helm

A microservices e-commerce application (Stan's Robot Shop) deployed on **Amazon EKS** in `ap-south-1` (Mumbai) using **eksctl** and **Helm**, exposed to the internet through the **AWS Load Balancer Controller**.

> Learning project. Base app: [Instana Robot Shop](https://github.com/instana/robot-shop). Helm chart and walkthrough: [uniquesreedhar/RobotShop-Project](https://github.com/uniquesreedhar/RobotShop-Project). All AWS resources were deleted after testing to avoid cost.

## What was deployed

12 pods, all `Running` with 0 restarts:

| Type | Pods |
|---|---|
| Application services | web, catalogue, user, cart, shipping, payment, ratings, dispatch |
| Data and messaging | MongoDB, MySQL, Redis (StatefulSet), RabbitMQ |

Cluster: EKS (Kubernetes 1.34), one managed node group `ecommerce-nodes`, 2 x `t3.medium` nodes.

## Architecture

```text
Browser
   |
AWS load balancer (created by the AWS Load Balancer Controller from the Ingress)
   |
EKS cluster (ap-south-1)
   |-- web (nginx + AngularJS UI)
   |      |-- catalogue (Node.js)  --> MongoDB
   |      |-- user (Node.js)       --> MongoDB, Redis
   |      |-- cart (Node.js)       --> Redis
   |      |-- shipping (Java)      --> MySQL
   |      |-- payment (Python)     --> RabbitMQ
   |      |-- ratings (PHP)        --> MySQL
   |      `-- dispatch (Go)        <-- RabbitMQ
   `-- Redis uses a 1Gi EBS volume (gp2) through the EBS CSI driver
```

## Components set up

- **EKS cluster and managed node group** with `eksctl`
- **IAM OIDC provider** so pods can assume IAM roles (IRSA)
- **AWS Load Balancer Controller** (Helm chart 1.5.5, controller v2.5.4) with its own IAM policy and service account
- **Amazon EBS CSI driver** (EKS add-on) with an IAM role, for PersistentVolumeClaims
- **Robot Shop Helm chart** in the `robot-shop` namespace
- **Ingress** that creates the internet-facing load balancer

## Steps

Everything ran in AWS CloudShell. Replace `<ACCOUNT_ID>` with your own AWS account ID.

### 1. Create the cluster

```bash
eksctl create cluster \
  --name ecommerce-eks \
  --region ap-south-1 \
  --nodegroup-name ecommerce-nodes \
  --node-type t3.medium \
  --nodes 2 --nodes-min 1 --nodes-max 3
```

### 2. Associate the IAM OIDC provider

```bash
export cluster_name=ecommerce-eks
eksctl utils associate-iam-oidc-provider --cluster $cluster_name --region ap-south-1 --approve
```

### 3. AWS Load Balancer Controller

```bash
curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.5.4/docs/install/iam_policy.json
aws iam create-policy --policy-name AWSLoadBalancerControllerIAMPolicy --policy-document file://iam_policy.json

eksctl create iamserviceaccount \
  --cluster=$cluster_name --region ap-south-1 \
  --namespace=kube-system --name=aws-load-balancer-controller \
  --role-name AmazonEKSLoadBalancerControllerRole \
  --attach-policy-arn=arn:aws:iam::<ACCOUNT_ID>:policy/AWSLoadBalancerControllerIAMPolicy \
  --approve

helm repo add eks https://aws.github.io/eks-charts
helm repo update eks
export vpc_id=$(aws eks describe-cluster --name $cluster_name --region ap-south-1 \
  --query "cluster.resourcesVpcConfig.vpcId" --output text)

helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system --version 1.5.5 \
  --set clusterName=$cluster_name \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set region=ap-south-1 --set vpcId=$vpc_id

kubectl get deployment -n kube-system aws-load-balancer-controller   # READY 2/2
```

### 4. EBS CSI driver

```bash
eksctl create iamserviceaccount \
  --name ebs-csi-controller-sa --namespace kube-system \
  --cluster $cluster_name --region ap-south-1 \
  --role-name AmazonEKS_EBS_CSI_DriverRole --role-only \
  --attach-policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy \
  --approve

eksctl create addon --name aws-ebs-csi-driver --cluster $cluster_name --region ap-south-1 \
  --service-account-role-arn arn:aws:iam::<ACCOUNT_ID>:role/AmazonEKS_EBS_CSI_DriverRole --force
```

### 5. Deploy the application

```bash
git clone https://github.com/uniquesreedhar/RobotShop-Project.git
cd RobotShop-Project/EKS/helm
kubectl create ns robot-shop
helm install robot-shop --namespace robot-shop .
kubectl apply -f ingress.yaml -n robot-shop
kubectl get pods,svc,ingress,pvc -n robot-shop
```

### 6. Test

Open the load balancer address from `kubectl get ingress -n robot-shop`, register a user, add a product to the cart and place an order. The order appeared in the order history, which confirms the web, user, cart, catalogue, shipping and payment services and their data stores work together.

## Problems hit and how they were fixed

| Problem | Cause | Fix |
|---|---|---|
| Node pods would be too tight on `t3.small` | 2 GB RAM and a low pod limit per node, with system pods already running | Used `t3.medium` |
| `bash: ...: No such file or directory` on `helm install` | Pasted a `<PLACEHOLDER>` literally, and `<` is a shell redirect | Replaced placeholders with real values, or set shell variables |
| Tutorial command failed | A stray `\` before `--set serviceAccount.create=false` | Removed it |
| Risk of `AccessDenied` from the controller | The IAM policy is pinned to v2.5.4 | Pinned Helm chart `1.5.5`, which ships controller v2.5.4 |
| `eksctl delete cluster` failed with `ExpiredToken` | CloudShell session credentials expired during the 10+ minute delete | Re-signed in, refreshed credentials, reran the delete (it resumes from where it stopped) |

## Observations

- Only Redis had a PersistentVolumeClaim (1Gi, `gp2`, `Bound`). MongoDB and MySQL did not use EBS in this chart, so their data would not survive a pod reschedule. For anything beyond a demo, use StatefulSets with PVCs or managed databases (RDS, DocumentDB).
- The chart's `web` Service is also type `LoadBalancer`, so two load balancers were created (one from the Service, one from the Ingress). Traffic in the demo went through the Ingress. In a real setup the Service should be `ClusterIP` behind the single Ingress to save cost.
- The Helm release uses default credentials and no TLS. Not suitable for production without secrets management, HTTPS (ACM) and network policies.

## Cleanup (order matters)

```bash
kubectl delete ingress --all -n robot-shop      # removes the load balancer first
helm uninstall robot-shop -n robot-shop
kubectl delete pvc --all -n robot-shop
helm uninstall aws-load-balancer-controller -n kube-system
eksctl delete addon --name aws-ebs-csi-driver --cluster ecommerce-eks --region ap-south-1
eksctl delete cluster --name ecommerce-eks --region ap-south-1 --wait
```

Then verify nothing is left: no EKS clusters, load balancers, EC2 instances, unattached volumes, NAT gateways, Elastic IPs or `eksctl-*` CloudFormation stacks.

## Cost notes

The EKS control plane costs about $0.10/hr, plus two `t3.medium` nodes, the load balancers and NAT gateway. The cluster ran for about an hour and was deleted the same day.

## Screenshots

Add these to an `images/` folder (blur your AWS account ID first):

- `store-home.png`: storefront through the load balancer
- `order-placed.png` and `order-history.png`: a completed order
- `kubectl-get-all.png`: pods, services, ingress and PVC
- `helm-list.png`: both Helm releases `deployed`
- `eks-nodes.png`: the two `Ready` nodes

## Next steps

- Provision the VPC and EKS with Terraform instead of eksctl
- CI/CD with GitHub Actions, and GitOps with Argo CD
- Monitoring with Prometheus and Grafana
- HTTPS with ACM, and managed databases
