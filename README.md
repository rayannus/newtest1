# newtest1

This repository contains a basic Terraform configuration for AWS infrastructure.

## Getting Started

1. Clone this repository.
2. Install Terraform (https://www.terraform.io/downloads.html).
3. Set your AWS credentials as environment variables:
   - AWS_ACCESS_KEY_ID
   - AWS_SECRET_ACCESS_KEY
4. Run `terraform init` to initialize the Terraform working directory.
5. Run `terraform plan` to see the execution plan.
6. Run `terraform apply` to apply the changes.

## Cost Optimization

- No actual resources are provisioned at this stage.
- Terraform state is stored locally for minimal cost during development/testing.
- Follow best practices for clean, resource-efficient IaC patterns as the project evolves.
