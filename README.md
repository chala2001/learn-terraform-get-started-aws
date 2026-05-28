# Learn Terraform — Get Started with AWS

A small Terraform configuration that provisions networking on AWS, based on HashiCorp's
[Get Started with Terraform on AWS](https://developer.hashicorp.com/terraform/tutorials/aws-get-started)
tutorial. It defines an AWS VPC with public and private subnets and looks up the latest
Ubuntu 24.04 AMI, with an EC2 instance ready to be enabled.

## What it builds

- **AWS provider** pinned to `~> 5.92` (currently locked at `5.100.0`), targeting the `us-west-2` region.
- **VPC** named `example-vpc` (`10.0.0.0/16`) using the [`terraform-aws-modules/vpc/aws`](https://registry.terraform.io/modules/terraform-aws-modules/vpc/aws/latest) module (`v5.19.0`):
  - Spread across availability zones `us-west-2a`, `us-west-2b`, and `us-west-2c`.
  - Private subnets: `10.0.1.0/24`, `10.0.2.0/24`.
  - Public subnet: `10.0.101.0/24`.
  - DNS hostnames enabled.
- **AMI lookup** — a data source that resolves the most recent Canonical Ubuntu 24.04 (Noble) amd64 server image.
- **EC2 instance** (`aws_instance.app_server`) — currently **commented out** in [main.tf](main.tf). Uncomment it to launch a `t3.micro` instance into the VPC's first private subnet.

## Project structure

| File | Purpose |
| --- | --- |
| [terraform.tf](terraform.tf) | Required Terraform version (`>= 1.2`) and the AWS provider requirement. |
| [main.tf](main.tf) | Provider config, VPC module, Ubuntu AMI data source, and the (commented) EC2 instance. |
| [variables.tf](variables.tf) | Input variables for the instance name and type. |
| [outputs.tf](outputs.tf) | Output for the instance's private DNS name (commented out alongside the instance). |
| [.terraform.lock.hcl](.terraform.lock.hcl) | Dependency lock file recording the resolved provider versions and hashes. |

## Input variables

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| `instance_name` | Value of the EC2 instance's `Name` tag. | `string` | `"chalaka terraform"` |
| `instance_type` | The EC2 instance's type. | `string` | `"t3.micro"` |

## Outputs

| Name | Description |
| --- | --- |
| `instance_hostname` | Private DNS name of the EC2 instance. *(Commented out until the EC2 instance is enabled.)* |

## Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/install) `>= 1.2`.
- An AWS account with credentials configured for the AWS CLI / SDK (for example via `aws configure`, environment variables, or an SSO profile).

## Usage

```bash
# Initialize the working directory and download the provider and module.
terraform init

# Review the planned changes.
terraform plan

# Create the infrastructure.
terraform apply

# Tear everything down when you're done.
terraform destroy
```

Override a variable at apply time, for example:

```bash
terraform apply -var "instance_name=my-server" -var "instance_type=t3.small"
```

## Enabling the EC2 instance

By default only the VPC and AMI lookup are active. To also launch a server:

1. Uncomment the `aws_instance "app_server"` block in [main.tf](main.tf).
2. Uncomment the `instance_hostname` output in [outputs.tf](outputs.tf).
3. Run `terraform apply`.

## Notes

- State files (`*.tfstate`) and the local `.terraform/` directory are intentionally excluded via [.gitignore](.gitignore), as state can contain sensitive infrastructure details.
- Applying this configuration creates real AWS resources that **may incur costs**. Remember to run `terraform destroy` when finished.
