# BlueVault — Cloud-Native Financial Services Platform

> A multi-module financial-services web application packaged for containerized deployment, with AWS infrastructure provisioning, Ansible-based host configuration, Jenkins CI/CD, and Kubernetes orchestration.

## Project overview

BlueVault brings together a home/landing experience and financial utility modules:
- EMI calculator
- SIP calculator
- Loan application workflow
- MySQL persistence for the loan module

The repository materials include application source, Dockerfiles and Docker Compose definitions, Kubernetes manifests, a Jenkins pipeline, Terraform infrastructure code, and Ansible playbooks.

## Architecture at a glance

```text
Developer
   |
   v
Git repository
   |
   v
Jenkins pipeline
   |-- Clone source
   |-- Build Docker image
   |-- Push image to registry
   |-- Update Kubernetes deployment
   |
   v
Kubernetes cluster on AWS
   |-- Ingress / service routing
   |-- Home, EMI, SIP and Loan modules
   |-- MySQL persistent storage (loan module)
   |
   v
End users

Terraform provisions AWS networking and EC2 infrastructure.
Ansible configures Jenkins and Kubernetes nodes.
```

## Technology stack

| Area | Technologies evidenced in the project files |
|---|---|
| Cloud / Infrastructure | AWS, EC2, VPC, subnets, Internet Gateway, route tables, security groups |
| Infrastructure as Code | Terraform |
| Configuration management | Ansible |
| CI/CD | Jenkins Pipeline, Git integration |
| Containers | Docker, Docker Compose |
| Orchestration | Kubernetes, kubectl, kubeadm, CRI-O |
| Networking / Routing | Kubernetes Services, NGINX Ingress |
| Storage | MySQL, PersistentVolume / PersistentVolumeClaim manifests, Amazon EFS notes |
| Application | HTML, CSS, JavaScript, Python / Flask (module-specific) |

## Repository layout

```text
.
├── application/              # Frontend and backend application source
├── infrastructure/
│   └── terraform/
│       └── main.tf           # AWS infrastructure definitions
├── automation/
│   └── ansible/              # Jenkins and Kubernetes node playbooks
├── ci-cd/
│   └── Jenkinsfile           # Build, push and deployment pipeline
├── kubernetes/               # Deployments, services, ingress and storage manifests
├── docs/                     # Setup and operational notes
└── README.md
```

## CI/CD workflow

The Jenkinsfile describes these stages:
1. Clone the application repository using Jenkins-managed credentials.
2. Build a Docker image with a build-number tag.
3. Push the image to a container registry using Jenkins credentials.
4. Update the Kubernetes Deployment image to trigger a rollout.

Configure the credential IDs and image/repository placeholders for your own environment before running the pipeline.

## Infrastructure automation

### Terraform
The Terraform configuration describes AWS networking resources and EC2 instances for Jenkins and Kubernetes infrastructure.

### Ansible
The playbooks automate:
- Jenkins, Java, Docker, Git and kubectl installation on the Jenkins host.
- Kubernetes node prerequisites, kernel modules, sysctl settings, CRI-O and Kubernetes packages.

## Getting started

This repository is a project source bundle, not a one-click deployment. Adapt environment-specific values before use.

1. Install Git, Terraform, Ansible, Docker, kubectl and the AWS CLI.
2. Configure AWS credentials locally using an IAM identity with only the permissions required.
3. Review and update the AWS region, AMI IDs, key-pair name, instance sizes, CIDR ranges and inventory values.
4. Review all security group rules and restrict administrative / control-plane ports to trusted source IP ranges.
5. Run `terraform fmt` and `terraform validate`, then inspect `terraform plan` before applying.
6. Update Ansible inventory with your hosts and SSH key path.
7. Configure Jenkins credentials in Jenkins Credentials; do not put passwords or tokens in the Jenkinsfile.
8. Update Kubernetes image names, namespaces, domains, storage classes and secret references for your cluster.
9. Build and test application containers before deploying manifests.

## Security notes

- Never commit AWS access keys, SSH private keys, Docker Hub tokens, passwords, kubeconfig files, Terraform state, or `.env` files.
- Use Jenkins Credentials or a managed secret store for registry and Git credentials.
- Rotate any credential that may have been shared in an archive or chat.
- The supplied Terraform examples include broad inbound rules and demo SSH/password-authentication configuration. Tighten these before any deployment; do not expose Kubernetes control-plane, etcd, kubelet, SSH or cluster-internal ports to the public internet.
- Replace all `<PLACEHOLDER>` values with environment-specific values.
- Review cloud costs before provisioning EC2, EBS, EFS, load balancers or NAT resources.

## Current project status

This repository documents the supplied project materials and configuration. A successful end-to-end deployment, live availability, monitoring dashboards, and production readiness are **not asserted** by this README. Add screenshots, test results and deployment evidence after completing and verifying the deployment.

## Future improvements

- Add automated tests and image vulnerability scanning to the pipeline.
- Add resource limits, readiness/liveness probes and NetworkPolicies.
- Add centralized metrics and dashboards with Prometheus and Grafana.
- Add TLS certificate management and domain/DNS automation.
- Harden IAM, SSH access and Kubernetes network policies.

## License

Add a license only after deciding how you want others to use this project.
