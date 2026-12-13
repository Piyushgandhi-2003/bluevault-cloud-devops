# Security review before publishing or deploying

The supplied archive contained credential-like material in a Docker registry command and demo infrastructure bootstrap configuration. Those materials have not been copied into this public-ready package.

Before publishing:
- Rotate the Docker Hub token/password and any other credential that appeared in the original archive.
- Do not publish private keys, kubeconfig files, Terraform state, or `.env` files.
- Restrict SSH and Kubernetes control-plane / etcd / kubelet / cluster networking to trusted CIDRs or private networks.
- Replace demo hostnames, image names, repository URLs, AMI IDs, key-pair names, IP addresses and other environment-specific values.
- Review Terraform user-data and SSH authentication settings; use key-based access and least-privilege IAM.
- Run a secret scanner (for example, Gitleaks) over the final repository before pushing.
