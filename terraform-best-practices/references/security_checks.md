# Terraform Security Checks

Common security pitfalls to look for during code reviews:

## Network Security
- **Open Security Groups**: Avoid `0.0.0.0/0` in ingress rules, especially for port `22` (SSH) and `3389` (RDP).
- **Public Access**: Ensure S3 buckets, RDS instances, and EKS endpoints are private by default.
- **Unused Ports**: Only open the minimum necessary ports for the application.

## Data Protection
- **Encryption at Rest**: Always enable encryption for S3 buckets, EBS volumes, RDS databases, and SNS/SQS queues.
- **SSL/TLS**: Use HTTPS listeners for load balancers and ensure minimum TLS versions are enforced.

## Identity and Access Management (IAM)
- **Least Privilege**: Grant only the minimum permissions required for roles and users.
- **Wildcard Permissions**: Avoid using `*` in IAM policy actions (e.g., `s3:*`) or resources.
- **No Access Keys**: Prefer IAM roles for instances and service accounts over hardcoded credentials.

## Sensitive Information
- **No Hardcoded Secrets**: Never store API keys, database passwords, or private keys in `.tf` or `.tfvars` files.
- **Sensitive Variables**: Mark variables containing sensitive data as `sensitive = true`.
- **Backend Secrets**: Ensure the remote backend itself is encrypted and access-controlled.
