# Terraform Naming Conventions

## General Rules
- Always use **`snake_case`**.
- Names should be lowercase and contain only alphanumeric characters and underscores.
- Do not repeat the resource type in the name (e.g., `resource "aws_db_instance" "production" {}` is better than `resource "aws_db_instance" "production_db" {}`).

## Resource Naming Examples

| Resource Type | Good Name | Bad Name | Reason |
|---------------|-----------|----------|--------|
| `aws_instance` | `web_server` | `WebServer1` | Not snake_case |
| `aws_s3_bucket` | `logs` | `s3_bucket_logs` | Redundant type in name |
| `aws_vpc` | `primary` | `vpc-primary` | Hyphens not allowed in HCL identifiers |
| `aws_security_group` | `ssh_access` | `ssh` | Too generic |

## Variable Naming
- Use descriptive names that imply the purpose (e.g., `enable_public_access` instead of `public`).
- For counts, use plural (e.g., `subnets` instead of `subnet_list`).

## Output Naming
- Use the resource name as a prefix (e.g., `instance_id` instead of `id`).
- For module outputs, include the module purpose if ambiguous.
