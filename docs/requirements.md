# LAB-TF-01: Development Network Requirements

## Status

Proposed design. No infrastructure has been deployed by this project.

## Business Requirement

Provide a dedicated AWS development network for a future application
and database.

Manage the infrastructure using Terraform, version-controlled in GitHub,
with validation, planning, deployment and cleanup through GitHub Actions.

## Target Environment

- Environment: dev
- AWS Region: us-east-1
- AWS account: the authorised training account
- Project: lab-tf-01

## Proposed Network Design

- One dedicated VPC using IPv4 CIDR 10.40.0.0/16.
- Two selected Availability Zones:
  - Zone A: us-east-1b (Zone ID: use1-az6).
  - Zone B: us-east-1f (Zone ID: use1-az5).
- One public subnet and one private subnet in each Availability Zone.

| Subnet | Availability Zone | Proposed CIDR |
|---|---|---|
| Public A | us-east-1b  | 10.40.1.0/24 |
| Public B | us-east-1f | 10.40.2.0/24 |
| Private A | us-east-1b | 10.40.11.0/24 |
| Private B | us-east-1f  | 10.40.12.0/24 |

## Address-Range Review

Existing VPCs in the training account in us-east-1 were checked.

- Existing default VPC: vpc-0d90beb95ca219ab5
- Existing IPv4 range: 172.31.0.0/16
- Selected lab VPC range: 10.40.0.0/16
- Result: no overlap with the VPC range returned by this check.

All four proposed subnet ranges are inside 10.40.0.0/16 and do not
overlap with one another.

This check covers the current account and Region only.
Connectivity to other networks is outside this lab scope.
Reassess address overlap before introducing such connectivity.

## Routing and Security

- Attach one internet gateway to the VPC.
- Associate both public subnets with a public route table.
- Add a public default route: 0.0.0.0/0 to the internet gateway.
- Associate both private subnets with a private route table.
- Give private subnets no default internet route.
- Keep automatic public IPv4 assignment disabled.
- Create an application security group with no inbound rules.
- Explicitly allow outbound traffic from that security group for this lab.
- Do not modify the default VPC or resources belonging to other labs.

## Terraform and Delivery Requirements

- Separate configuration into focused Terraform files.
- Declare Terraform and AWS provider version constraints.
- Commit the Terraform provider dependency lock file.
- Configure encrypted, versioned remote state and state locking.
- Keep state, saved plans and credentials out of Git.
- Restrict access to state and plan artifacts.
- Run formatting and validation checks automatically.
- Generate and review a plan before deployment.
- Apply the reviewed saved plan through a controlled workflow.
- Require fresh review if a new plan is generated.
- Do not give untrusted pull-request code access to AWS credentials.
- Provide a separately controlled cleanup workflow.

## Resource Tags

Apply these tags to resources that support them:

- Project: lab-tf-01
- Environment: dev
- ManagedBy: Terraform

## Out of Scope

- EC2 instances and running applications
- ECS or Kubernetes clusters
- RDS databases
- Load balancers
- NAT gateways
- Public IPv4 allocations
- Connectivity to other VPCs or on-premises networks

## Acceptance Criteria

1. Automated formatting and validation checks pass.
2. The reviewed plan targets the correct AWS account and Region.
3. The plan contains only intended lab resources and changes.
4. The VPC uses the approved address range.
5. Four subnets exist across two Availability Zones with the approved CIDRs.
6. Public subnets use the route table with the internet-gateway route.
7. Private subnets have no default internet route.
8. Automatic public IPv4 assignment is disabled on all four subnets.
9. The application security group has no inbound rules.
10. Required tags are present on taggable resources.
11. Remote state has encryption, versioning and restricted access;
    state locking is configured and tested.
12. Terraform outputs expose the VPC, subnet and security-group IDs.
13. A plan after successful deployment reports no unexpected changes.
14. Pipeline checks and AWS console inspection confirm the configuration.
15. The cleanup workflow removes the lab network without affecting
    other resources.

## Cost and State Lifecycle

The network scope excludes hourly compute, NAT gateway, load balancer
and public IPv4 charges.

Remote-state storage, requests and CI usage may incur charges.

Network cleanup must preserve the state backend. Backend cleanup is a
separate operation performed only after its managed resources have been
removed and the required state records have been handled appropriately.

## Decisions Still to Confirm

- GitHub-to-AWS authentication allowed by the training account
- Remote-state bootstrap method and required permissions
- Terraform and provider versions
- Deployment approval mechanism
