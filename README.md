# LAB-TF-01: AWS Network Automation with Terraform

## Objective

Learn Terraform by building and managing an AWS network through
a GitHub Actions pipeline.

## Planned Infrastructure

- One dedicated VPC.
- Two public subnets across two Availability Zones.
- Two private subnets across two Availability Zones.
- An internet gateway.
- Route tables, routes and subnet associations.
- An application security group.

Private subnets will initially have no internet access.

## Tools

- Terraform: infrastructure configuration and lifecycle management.
- Git and GitHub: version control and code review.
- GitHub Actions: automated validation, planning and deployment.
- AWS: infrastructure hosted in us-east-1.

## Planned Delivery Process

1. Make changes on a feature branch.
2. Open a pull request.
3. Run automated formatting and validation checks.
4. Generate and review a Terraform plan.
5. Apply the reviewed plan through a controlled workflow.
6. Verify the resources.
7. Remove lab resources through a controlled cleanup workflow.

## State and Security

Remote state and locking will be configured before network deployment.

Do not commit credentials, Terraform state or saved plan files.
Commit .terraform.lock.hcl when generated.

Authentication and state-backend setup must respect the
AWS training account's permissions.

## Cost and Cleanup

The initial network excludes EC2 instances, NAT gateways,
load balancers, databases and public IPv4 allocations.

Remote-state storage and requests may incur small charges.
GitHub Actions usage is subject to the account's allowance.

Review the Terraform plan before deployment or cleanup.
Cleanup must target only resources managed by this lab.

## Current Status

Project setup in progress.
No infrastructure has been deployed by this project.
