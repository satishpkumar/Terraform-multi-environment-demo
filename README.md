# Terraform Multi-Environment Demo

## Overview

This project demonstrates how Terraform can use environment-specific variable files (`.tfvars`) to deploy infrastructure using the same codebase across multiple environments.

The goal of the project is to understand:

* Terraform Variables
* tfvars Files
* Variable Precedence
* Environment-Specific Configuration
* Relationship Between Configuration and State

The project provisions an AWS VPC using different values for Development, QA, and Production environments.

---

## Project Structure

```text
terraform-multi-environment-demo

├── main.tf
├── variables.tf
├── outputs.tf

├── dev.tfvars
├── qa.tfvars
└── prod.tfvars
```

---

## Variables Configuration

All variables are declared without default values.

Example:

```hcl
variable "aws_region" {
  type = string
}

variable "vpc_cidr" {
  type = string
}

variable "vpc_name" {
  type = string
}
```

Terraform expects values to be supplied externally through tfvars files.

---

## Environment Configuration

### Development

```hcl
aws_region = "ap-south-1"
vpc_cidr   = "10.0.0.0/16"
vpc_name   = "dev-vpc"
```

### QA

```hcl
aws_region = "ap-south-1"
vpc_cidr   = "172.16.0.0/16"
vpc_name   = "qa-vpc"
```

### Production

```hcl
aws_region = "ap-south-1"
vpc_cidr   = "192.168.0.0/16"
vpc_name   = "prod-vpc"
```

---

## Usage

### Development Environment

```bash
terraform plan -var-file="dev.tfvars"
terraform apply -var-file="dev.tfvars"
```

### QA Environment

```bash
terraform plan -var-file="qa.tfvars"
terraform apply -var-file="qa.tfvars"
```

### Production Environment

```bash
terraform plan -var-file="prod.tfvars"
terraform apply -var-file="prod.tfvars"
```

---

## Variable Precedence

Terraform evaluates variable values from multiple sources.

Highest precedence:

```text
1. Command Line (-var)

2. Variable Files (-var-file)

3. terraform.tfvars / *.auto.tfvars

4. Environment Variables (TF_VAR_*)

5. Default Values in variables.tf
```

This project primarily demonstrates the use of `-var-file` for environment-specific deployments.

---

## Key Learning Outcome

This project demonstrates that:

```text
Same Terraform Code
            +
Different tfvars Files
            =
Different Configuration Values
```

For example:

```text
dev.tfvars  -> dev-vpc

qa.tfvars   -> qa-vpc

prod.tfvars -> prod-vpc
```

without modifying the Terraform source code.

---

## Important Observation

While testing the project, it was observed that applying different tfvars files sequentially did not create multiple VPCs simultaneously.

Example:

```text
Apply dev.tfvars
    ↓
Creates dev-vpc

Apply qa.tfvars
    ↓
Updates dev-vpc to qa-vpc

Apply prod.tfvars
    ↓
Updates qa-vpc to prod-vpc
```

This occurs because all deployments share the same Terraform state file.

Terraform tracks resources using state, and therefore treats the infrastructure as the same deployment with different configuration values.

---

## Important Note

Using multiple tfvars files alone does not provide environment isolation.

To maintain Dev, QA, and Production environments simultaneously, separate state management is required through approaches such as:

* Terraform Workspaces
* Separate Backend Configurations
* Separate State Files
* Separate S3 Backend Keys

This project intentionally focuses on environment-specific configuration using tfvars files and serves as a foundation for workspace-based environment isolation.

---

## Repository Note

This repository includes:

```text
dev.tfvars
qa.tfvars
prod.tfvars
```

for demonstration and educational purposes.

The values contained in these files are non-sensitive sample configurations and are intentionally committed to GitHub to illustrate multi-environment deployments.

In production environments, tfvars files often contain sensitive or environment-specific information and are typically excluded from version control and managed securely through CI/CD pipelines, secret management solutions, or Terraform Cloud workspaces.

---

## Terraform Concepts Demonstrated

* Variables
* tfvars Files
* Variable Precedence
* Environment-Specific Configuration
* Infrastructure as Code (IaC)
* State Management Concepts
* Multi-Environment Deployment Patterns

---

## Cleanup

```bash
terraform destroy -var-file="dev.tfvars"
```

or

```bash
terraform destroy -var-file="qa.tfvars"
```

or

```bash
terraform destroy -var-file="prod.tfvars"
```
