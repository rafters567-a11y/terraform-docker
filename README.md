# terraform-docker
# Terraform Docker Container (IaC)

Provisioning a local Docker container with Terraform and the Docker provider.

## What I did
1. Installed Terraform on an AWS EC2 Ubuntu server that already had Docker.
2. Wrote `main.tf` using the `kreuzwerker/docker` provider. It pulls the `nginx:latest` image and runs a container named `terraform-nginx`, mapping host port 8081 to container port 80.
3. Ran `terraform init` to download the provider, and `terraform validate` to check the code.
4. Ran `terraform plan` before applying. It showed 2 resources to add.
5. Ran `terraform apply`, which created the image and the container.
6. Verified with `docker ps` and `curl localhost:8081`, which returned the nginx welcome page.
7. Checked the state with `terraform state list` and `terraform state show docker_container.nginx`.
8. Ran `terraform destroy`, which removed both resources.

## Files
| File | Description |
|---|---|
| `main.tf` | Terraform configuration |
| `execution-logs.txt` | Combined output of init, plan, apply, state and destroy |
| `1-init.log` ... `5-destroy.log` | The same logs, one per command |

## Commands used
terraform init
terraform validate
terraform plan -out=tfplan
terraform apply tfplan
terraform state list
terraform state show docker_container.nginx
terraform destroy -auto-approve

## Outcome
Learned how infrastructure can be described as code, previewed with `plan`, created with `apply`, inspected through the state, and removed cleanly with `destroy`.
