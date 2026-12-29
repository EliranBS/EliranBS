# Eliran Ben Shitrit

**DevOps Engineer · CI/CD, developer tooling and infrastructure automation**

I build tools for development teams. I’m especially interested in what happens when a message arrives twice, a build fails halfway through a release, or a Kubernetes service looks healthy but has no ready backends.

## Featured work

### [DevOps Intake Automation](https://github.com/EliranBS/devops-intake-automation)

What happens if a VM request arrives twice? Run `python -m src.intake.vm_replay` from the repository root with Python 3.11+. The first process records a synthetic request in SQLite and exits. A new process gets the same message and returns `duplicate`. One record remains. The demo runs offline and needs no credentials.

[Replay demo](https://github.com/EliranBS/devops-intake-automation/blob/5f76085c76096dee4ae7b26d86aae424c117051f/src/intake/vm_replay.py) · [Regression tests](https://github.com/EliranBS/devops-intake-automation/blob/5f76085c76096dee4ae7b26d86aae424c117051f/tests/unit/test_vm_replay.py) · [Intake pipeline](https://github.com/EliranBS/devops-intake-automation/blob/5f76085c76096dee4ae7b26d86aae424c117051f/src/intake/pipeline.py)

### [Manual CI Server](https://github.com/EliranBS/manual_ci_server)

This Flask controller matches the full branch name on each GitHub push, ignores tags and deletions, and uses Docker Compose to test services before promotion. What happens when one service passes and the next test runner crashes? The offline tests simulate both outcomes and check that only the passing service gets promoted.

[Webhook handler](https://github.com/EliranBS/manual_ci_server/blob/40db09268987f0d95aa8f937e6352c295d4b8e2c/app.py#L104-L230) · [Routing and promotion tests](https://github.com/EliranBS/manual_ci_server/blob/40db09268987f0d95aa8f937e6352c295d4b8e2c/tests/test_promotion.py)

### [Terraform and Kubernetes](https://github.com/EliranBS/Terraform-K8S)

A Minikube lab that deploys NGINX with Terraform. A read-only Python check follows the Deployment through the NodePort Service to a ready endpoint. You can run the tests without a cluster using simulated `kubectl` responses.

[Deployment](https://github.com/EliranBS/Terraform-K8S/blob/cf4929f9dd951c7b1b383acb005b076569efe00a/deployment.tf) · [Service](https://github.com/EliranBS/Terraform-K8S/blob/cf4929f9dd951c7b1b383acb005b076569efe00a/service.tf) · [Readiness check](https://github.com/EliranBS/Terraform-K8S/blob/cf4929f9dd951c7b1b383acb005b076569efe00a/scripts/check_nginx.py) · [Offline tests](https://github.com/EliranBS/Terraform-K8S/blob/cf4929f9dd951c7b1b383acb005b076569efe00a/tests/test_check_nginx.py)

## Tools I work with

- **Delivery** — Jenkins, Azure DevOps, GitLab CI and GitHub Actions
- **Automation** — Python, PowerShell and Bash
- **Infrastructure** — Docker, Kubernetes, Terraform and AWS
