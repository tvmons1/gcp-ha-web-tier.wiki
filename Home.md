Created a production-style highly available GCP web-tier Terraform project featuring:

  - Custom VPC, private subnet, Cloud Router, and Cloud NAT
  - Multi-zone regional managed instance group
  - CPU autoscaling and HTTP autohealing
  - Global external HTTP load balancer and reserved IPv4 address
  - Health-check and optional IAP SSH firewall rules
  - Shielded VMs, OS Login, and dedicated least-privilege service account
  - Configurable variables, outputs, and example tfvars
  - Startup script installing nginx
  - GitHub Actions plan-only workflow using Workload Identity Federation
  - Architecture, deployment, WIF, security, and operations documentation
  - Committed-provider-ready .terraform.lock.hcl
