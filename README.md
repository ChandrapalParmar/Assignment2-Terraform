# Assignment2-Terraform

## Overview

This project provisions AWS infrastructure using Terraform.

## Resources Created

- VPC
- Public Subnet
- Internet Gateway
- Security Group
- EC2 Instance

## Prerequisites

- Terraform Installed
- AWS CLI Installed
- AWS Account
- Configured AWS Credentials

## Files

- provider.tf
- main.tf
- variables.tf
- outputs.tf

## Commands Used

### Initialize Terraform

```bash
terraform init
```

### Validate Configuration

```bash
terraform validate
```

### Preview Infrastructure

```bash
terraform plan
```

### Create Infrastructure

```bash
terraform apply
```

### Destroy Infrastructure

```bash
terraform destroy
```

## Output

Terraform successfully created:

- VPC
- Subnet
- Internet Gateway
- Security Group
- EC2 Instance

EC2 Public IP was generated successfully.

## Cleanup

All resources were removed successfully using:

```bash
terraform destroy
```

## Author

Chandrapal Parmar