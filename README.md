## Ashaye Adetomiwa

**DevOps Engineer. I build cloud infrastructure that other engineers can actually operate.**

Equally at home in a Jenkins, Maven and Nexus estate and in a Terraform, ArgoCD and
Kubernetes one, which is usually the same company eighteen months apart. :)

`AWS` · `Azure` · `Terraform` · `Kubernetes` · `Docker` · `ArgoCD` · `GitHub Actions` · `GitLab CI`
`Jenkins` · `Ansible` · `Helm` · `Prometheus` · `Grafana` · `Claude Code`

📍 Lagos, Nigeria · 🌐 [ashayelabs.xyz](https://www.ashayelabs.xyz/) · 💼 [LinkedIn](https://www.linkedin.com/in/tomiwa-ashaye/)

### Featured

**[petclinic-platform](https://github.com/Thormie-Harshey/petclinic-platform)**
Eight Spring Boot microservices on AWS EKS, deployed by an 11-person team I led across two
sprints. Terraform across dev and prod with S3 state and DynamoDB locking, ArgoCD
reconciling on merge, GitHub Actions building into ECR with commit-SHA tagging. No
long-lived credentials anywhere: OIDC federation for CI, IRSA for pods, External Secrets
Operator backed by Secrets Manager. One generic Helm chart serves all eight services.
Karpenter with Spot diversification for node scaling.

I owned the infrastructure layer: Config Server, Discovery Server, API Gateway, and the
namespace, ConfigMap, Secrets and Ingress definitions.

**[AgenticDevOps-with-Claude-Code](https://github.com/Thormie-Harshey/AgenticDevOps-with-Claude-Code)**
An agentic Terraform workflow with guardrails. Four scoped subagents (`tf-writer` generates
HCL, `security-auditor` and `cost-optimizer` review read-only on separate models,
`drift-detector` runs plan with detailed exit codes), seven skills, and three shell hooks
that block `terraform destroy` and `aws s3 rm` at the Bash layer before they execute. Two
MCP servers give the agents live AWS state and current provider docs.

The open issues and the "what I would do differently" section are the honest part. Known
gaps are filed, not hidden.

**[book-review-with-terraform](https://github.com/Thormie-Harshey/book-review-with-terraform)**
Three-tier AWS architecture with a dual ALB strategy, internet-facing for ingress and
internal for service-to-service. Security group chaining means each tier accepts traffic
only from its verified upstream security group, never from a CIDR range, so a compromise
in one tier stops there.

Also: [infra-epicbook](https://github.com/Thormie-Harshey/infra-epicbook) (three-tier on Azure, private endpoint for MySQL Flexible Server, NAT Gateway egress) ·
[php-web-app-iac](https://github.com/Thormie-Harshey/php-web-app-iac) (GitLab CI/CD provisioning Terraform, plan surfaced for review before apply) ·
[infra-jenkins](https://github.com/Thormie-Harshey/infra-jenkins) (zero-credential Jenkins to EKS via instance profile)

### Writing

I write about what breaks and how I fixed it.

- [Deployment is Day 1. Keeping it Alive is the Real Job](https://medium.com/@ashayeadetomiwa77/deployment-is-day-1-keeping-it-alive-is-the-real-job-ee5d7c15c84c)
- [Kubernetes Health Probes: Stop Assuming Your Pods Are Fine](https://medium.com/@ashayeadetomiwa77/kubernetes-health-probes-stop-assuming-your-pods-are-fine-f2e16bd3a5f0)
- [We Deployed 8 Microservices to AWS EKS as a Team. Here's What Actually Happened](https://tom-ashaye.hashnode.dev/we-deployed-8-microservices-to-aws-eks-as-a-team-here-s-what-actually-happened)
- [From Chaos to Container: Everything That Broke When I Dockerised EpicBook](https://medium.com/@ashayeadetomiwa77/from-chaos-to-container-everything-that-broke-when-i-dockerized-epicbook-and-how-i-fixed-it-fe040b264dda)

More on [Medium](https://medium.com/@ashayeadetomiwa77) and [Hashnode](https://tom-ashaye.hashnode.dev/).

⭐ Open to platform and DevOps engineering roles. Feel free to reach out.
