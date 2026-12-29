# Eliran Ben Shitrit

**DevOps Engineer · CI/CD, developer tooling and infrastructure automation**

I build tools for development teams. I’m especially interested in what happens when a message arrives twice, a build fails halfway through a release, or a Kubernetes service looks healthy but has no ready backends.

## Featured work

### [DevOps Intake Automation](https://github.com/EliranBS/devops-intake-automation)

What happens if the same VM request arrives after a worker restarts? This Python project turns Outlook-style messages into local Jira intake decisions. It stores correlation data in SQLite so a repeated message can point to the original request.

[Duplicate detection tests](https://github.com/EliranBS/devops-intake-automation/blob/e56cd933945e2ca84e5ef61e2d684c3fcd5318b7/tests/unit/test_sqlite_correlation_store.py) · [Intake pipeline](https://github.com/EliranBS/devops-intake-automation/blob/e56cd933945e2ca84e5ef61e2d684c3fcd5318b7/src/intake/pipeline.py)

### [Manual CI Server](https://github.com/EliranBS/manual_ci_server)

A small Flask controller for studying build promotion. The controller reads the branch from a webhook payload and checks it against an allowlist. It uses Docker Compose to start a test environment and evaluates each service’s test result before promotion.

[Inspect the webhook handler](https://github.com/EliranBS/manual_ci_server/blob/e310a49465c574fc7cb6e715599a4619bc5c24ab/app.py#L103-L223)

### [Terraform and Kubernetes](https://github.com/EliranBS/Terraform-K8S)

A local Minikube lab that deploys NGINX. Follow the pod labels from the Deployment to a NodePort Service to see how traffic reaches the workload.

[Deployment](https://github.com/EliranBS/Terraform-K8S/blob/ee305e7715078de328de871e4533113277ebfc7c/deployment.tf) · [Service](https://github.com/EliranBS/Terraform-K8S/blob/ee305e7715078de328de871e4533113277ebfc7c/service.tf)

## Tools I work with

- **Delivery** — Jenkins, Azure DevOps, GitLab CI and GitHub Actions
- **Automation** — Python, PowerShell and Bash
- **Infrastructure** — Docker, Kubernetes, Terraform and AWS
