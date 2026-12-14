# AWS 3-Tier Web Application

Terraform modules for a three-tier web app on AWS.

```
Internet → Load balancer (public) → EC2 Auto Scaling (private) → RDS PostgreSQL (isolated)
```

| Module | What it creates |
| --- | --- |
| `modules/network` | VPC, subnets across 2 availability zones, internet and NAT gateways |
| `modules/application` | Load balancer, Auto Scaling group running Nginx, IAM role |
| `modules/database` | Encrypted RDS instance reachable only from the app tier |

## Deploy

You need Terraform 1.5+, AWS credentials, and an S3 bucket and DynamoDB table for state.

1. Set your bucket and table in `versions.tf`.
2. Copy `terraform.tfvars.example` to `terraform.tfvars` and change the values, including the password.
3. Run:

```bash
terraform init
terraform plan
terraform apply
```

Run `terraform destroy` when you're done. The NAT gateway, load balancer and database cost money while they exist.

## Limits

This is a starting point, not a production setup: traffic is HTTP by default and there is a single NAT gateway.

## License

[MIT](LICENSE)
