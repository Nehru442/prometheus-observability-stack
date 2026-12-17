# Prometheus Observability Stack on AWS (Terraform + Docker Compose)

A monitoring stack of **Prometheus, Grafana, Node Exporter and Alertmanager**, provisioned on an AWS EC2 instance with **Terraform** and run with **Docker Compose**. I built it hands-on, adapted it to my own AWS account (Mumbai region), tightened its security, and tested alerting end to end.

> Based on the [DevOps Cube guide "Setting Up Prometheus Using Docker Compose & Terraform"](https://devopscube.com) and the [techiescamp/devops-projects](https://github.com/techiescamp/devops-projects) repository (`04-prometheus-observability-stack`). Credit to both for the original project. This repo documents my own build, changes and fixes.

## Architecture

```
 Your laptop (only allowed IP /32)
        |
        |  SSH 22 | Prometheus 9090 | Node Exporter 9100 | Alertmanager 9093 | Grafana 3000
        v
 +----------------- AWS (ap-south-1) -----------------+
 |  Security Group (ingress restricted to my IP /32)  |
 |   +------------- EC2 (Ubuntu 24.04, t3.small) ---+ |
 |   |  Docker network                              | |
 |   |  Node Exporter --> Prometheus --> Alertmanager |
 |   |                        |                     | |
 |   |                        +--> Grafana (dashboards)|
 |   +----------------------------------------------+ |
 +----------------------------------------------------+
```

| Component | Port | Role |
|---|---|---|
| Prometheus | 9090 | Scrapes metrics, evaluates alert rules |
| Node Exporter | 9100 | Exposes host CPU, memory, disk metrics |
| Alertmanager | 9093 | Receives and routes fired alerts |
| Grafana | 3000 | Dashboards (Prometheus data source, dashboard ID 10180) |

## What I built

- EC2 instance and security group created with **Terraform** (`terraform-aws/prometheus-stack`), with variables kept in `terraform-aws/vars/ec2.tfvars`.
- The four-container stack started with `docker compose`, driven by the `Makefile`.
- Grafana connected to Prometheus (`http://prometheus:9090`) with a node dashboard imported.
- Alert rules in `prometheus/alertrules.yml`: high CPU, high memory, high storage and an `InstanceDown` test rule.
- Alert lifecycle verified: **inactive → pending → firing → recovered**.

## My changes to the original

| Area | Original | Mine |
|---|---|---|
| Region | us-west-2 | ap-south-1 (Mumbai) |
| AMI | Hard-coded | Latest Ubuntu 24.04 looked up from the official SSM parameter |
| Instance | Arm `t4g.micro` | x86 `t3.small` (matches the AMI and gives the stack some headroom) |
| Network | Hard-coded IDs | Default VPC and subnet looked up with the AWS CLI |
| Security group | Open to `0.0.0.0/0` (including 80/443) | Only ports 22, 9090, 9100, 9093 and 3000, each limited to **my IP /32** |

## Problems I hit and how I fixed them

1. **Wrong region still in tfvars**: the template still had `us-west-2` values. Rewrote `ec2.tfvars` fully, including the ingress and egress blocks.
2. **Terraform "empty directory"**: ran `init` from `terraform-aws` instead of `terraform-aws/prometheus-stack`.
3. **Prometheus target DOWN (`context deadline exceeded`)**: the server was scraping Node Exporter and Alertmanager through its own **public IP**, but the security group only allowed my IP. A server cannot reach its own public IP through a rule that allows only my address. Switched `prometheus/prometheus.yml` and `prometheus/targets.json` to the instance's **private IP** and restarted Prometheus, and the target went **UP**. Do not re-run `make all` afterwards, because it writes the public IP back.
4. **`user_data` base64 warning**: harmless, because the provider does not double-encode it.
5. **Secrets hygiene**: the real `ec2.tfvars`, Terraform state and `.terraform/` are excluded by `.gitignore`. Only `ec2.tfvars.example` is committed. Also fixed a pattern bug (`vars/ec2.tfvars` only matches the repo root, so `**/ec2.tfvars` is used).

## Screenshots

| | |
|---|---|
| ![Grafana dashboard](docs/images/grafana-dashboard.png) | ![Target down](docs/images/target-down.png) |
| Grafana node dashboard | Prometheus target DOWN (before the fix) |
| ![Alert pending](docs/images/alert-pending.png) | ![Alert firing](docs/images/alert-firing.png) |
| Alert PENDING | Alert FIRING |
| ![docker ps](docs/images/docker-ps.png) | ![Terraform apply](docs/images/terraform-apply.png) |
| Four containers running | `terraform apply` complete |

## How to run

```bash
# 1. Prerequisites: AWS CLI configured, Terraform, an existing EC2 key pair
# 2. Create your variables file from the example and fill in your own values
cp terraform-aws/vars/ec2.tfvars.example terraform-aws/vars/ec2.tfvars

# 3. Provision the instance
cd terraform-aws/prometheus-stack
terraform init
terraform plan  --var-file=../vars/ec2.tfvars
terraform apply --var-file=../vars/ec2.tfvars

# 4. On the instance, start the stack
make all    # then, if your IP-restricted SG blocks the public IP,
            # replace the public IP with the private IP in prometheus/prometheus.yml
            # and prometheus/targets.json, and run: docker restart prometheus
```

Open `http://<public-ip>:3000` for Grafana and `http://<public-ip>:9090` for Prometheus. Both are reachable only from the IP set in your tfvars.

## Cleanup

```bash
cd terraform-aws/prometheus-stack
terraform destroy --var-file=../vars/ec2.tfvars
```

## What I learned

- How Prometheus, Node Exporter, Alertmanager and Grafana fit together.
- Writing alert rules in PromQL and observing the pending → firing lifecycle.
- Why a server cannot reach its own public IP through an IP-restricted security group, and how to use the private IP instead.
- Keeping Terraform variables, state and secrets out of Git.
- Least-privilege networking: only the needed ports, only my IP.

## Credits

- [DevOps Cube](https://devopscube.com): the original guide.
- [techiescamp/devops-projects](https://github.com/techiescamp/devops-projects): the original repository.