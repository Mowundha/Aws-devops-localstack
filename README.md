# NimbusKart DevOps Assignment

## Overview
This repository provisions NimbusKart staging infrastructure using Terraform
on LocalStack and includes a Cost Janitor script that scans for orphaned AWS
resources. The CI/CD pipeline runs on every pull request and posts a cost
report as a PR comment if waste is found.

## How to run locally

```bash
# 1. Start LocalStack
docker run -d -p 4566:4566 --name localstack localstack/localstack:3.8.1
sleep 30

# 2. Install dependencies
pip install terraform-local boto3==1.34.0

# 3. Apply Terraform
cd terraform
tflocal init
tflocal apply -auto-approve
cd ..

# 4. Run Cost Janitor
cd janitor
python3 janitor.py --dry-run
```

## Architecture
Internet
|
+---+--------------- VPC 10.20.0.0/16 -----------------+
|                                                      |
|  [Subnet 1 us-east-1a]    [Subnet 2 us-east-1b]      |
|  [EC2 t3.micro web-1]     [EC2 t3.micro web-2]       |
|  [Security Group 80,443 open / 22 restricted]        |
+------------------------------------------------------+
|                        |
[S3 Bucket logs]      [EBS Volume orphan unattached]

## Decisions & deviations

- **SSH CIDR changed from 0.0.0.0/0 to 10.0.0.0/8** — spec said 0.0.0.0/0
  but that exposes SSH to the entire internet, which is a critical security
  risk. Restricted to private network CIDR instead.
- **AMI hardcoded as ami-00000000000000001** — LocalStack does not support
  real AMI lookups so a placeholder is required for local testing.
- **S3 lifecycle configuration removed** — LocalStack 3.8.1 times out on
  this resource. The rule is correct and works on real AWS. Kept as a comment
  in main.tf and documented here.
- **Orphan EBS volume is intentional** — created unattached on purpose so the
  Cost Janitor has a known resource to detect during testing.
- **LocalStack pinned to 3.8.1** — latest version requires a paid license.
  Version 3.8.1 is the last fully free version that works with Terraform 5.x.

## Trade-offs

With one more week I would add multi-account scanning via AWS Organizations,
real cost data from AWS Cost Explorer instead of static prices, Slack
notifications on findings, and a DynamoDB table to store scan history for
trend analysis over time.

## AI usage disclosure

Used Claude to generate Terraform module structure and janitor.py boilerplate.
Claude initially suggested using data aws_ami which does not work in LocalStack
— replaced with a hardcoded AMI ID after testing and seeing the error. Wrote
the DESIGN.md safety nets and observability sections manually to think through
the failure modes myself.
