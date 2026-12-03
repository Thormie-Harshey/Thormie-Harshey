## Hi, I'm Tom

I'm a DevOps engineer who builds pipelines that are safe by default: every change scanned, every deploy reversible, and no long-lived credentials. I'm now growing into platform engineering, building the paved road other engineers ship on.

I also use AI agents to write and review infrastructure, with guardrails that stop them doing damage. And I teach: I've run DevOps sessions for ATC Africa's TechRise bootcamp and Build With Oyo.

`AWS` · `Azure` · `Terraform` · `Kubernetes` · `Docker` · `GitHub Actions` · `GitLab CI` · `Jenkins` · `ArgoCD` · `Helm` · `Ansible` · `Prometheus` · `Grafana` · `Claude Code`

### Featured projects

**[petclinic-platform](https://github.com/Thormie-Harshey/petclinic-platform)**
Eight Spring Boot microservices on AWS EKS, deployed by an eleven-person team I led. Terraform for dev and prod, GitOps with ArgoCD, and no long-lived credentials anywhere (OIDC for CI, IRSA for pods, External Secrets Operator). I owned the infrastructure layer.

**[cicd-security-gates](https://github.com/Thormie-Harshey/cicd-security-gates)**
A pipeline from commit to Kubernetes with five security and quality gates (lint, tests with enforced coverage, Semgrep, npm audit, Trivy), a manual approval gate, and blue-green production deploys that roll back automatically if health checks fail.

**[capstone-infra-platform](https://github.com/Thormie-Harshey/capstone-infra-platform)**
A three-tier app on AWS EKS, fully reproducible from code. Terraform builds the VPC and cluster, workloads run in private subnets behind Traefik, the API scales with HPA, and Kubernetes Secrets are encrypted with KMS.

**[AgenticDevOps-with-Claude-Code](https://github.com/Thormie-Harshey/AgenticDevOps-with-Claude-Code)**
AI agents that write and review Terraform, with guardrails. Four scoped subagents, and shell hooks that block `terraform destroy` and `aws s3 rm` before they run. Known gaps are filed as issues, not hidden.

**Also:** [owo-golden-path](https://github.com/Thormie-Harshey/owo-golden-path) (one command creates a new service with CI/CD and scanning built in) · [observability-platform](https://github.com/Thormie-Harshey/observability-platform) (metrics, logs and traces with Prometheus, Loki and Tempo) · [ansible-cis-compliance](https://github.com/Thormie-Harshey/ansible-cis-compliance) (audits and fixes 25 CIS controls across a server fleet) · [book-review-with-terraform](https://github.com/Thormie-Harshey/book-review-with-terraform) (three-tier AWS with security group chaining) · [infra-epicbook](https://github.com/Thormie-Harshey/infra-epicbook) (three-tier on Azure)

### Certifications

- [AWS Certified Solutions Architect, Associate](https://www.credly.com/badges/6e0007ed-4515-4d73-8790-b62ff91a6dac)
- [AWS Certified AI Practitioner](https://www.credly.com/go/YDn9dK74QGhORK8UaVZzbg)
- [Claude Certified Associate, Foundations](https://www.credly.com/badges/d4f3e4ae-2eb2-4875-abc2-9047953aaef6)

### Writing

I write about what breaks and how I fixed it.

- [We Deployed 8 Microservices to AWS EKS as a Team. Here's What Actually Happened](https://tom-ashaye.hashnode.dev/we-deployed-8-microservices-to-aws-eks-as-a-team-here-s-what-actually-happened)
- [Kubernetes Health Probes: Stop Assuming Your Pods Are Fine](https://medium.com/@ashayeadetomiwa77/kubernetes-health-probes-stop-assuming-your-pods-are-fine-f2e16bd3a5f0)
- [Deployment is Day 1. Keeping it Alive is the Real Job](https://medium.com/@ashayeadetomiwa77/deployment-is-day-1-keeping-it-alive-is-the-real-job-ee5d7c15c84c)

More on [Medium](https://medium.com/@ashayeadetomiwa77) and [Hashnode](https://tom-ashaye.hashnode.dev/).

### Contact

Based in Lagos, Nigeria, and open to DevOps engineering roles. [ashayeadetomiwa77@gmail.com](mailto:ashayeadetomiwa77@gmail.com) · [ashayelabs.xyz](https://www.ashayelabs.xyz/)
