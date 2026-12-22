# AWS IAM | Policy Examples

A small learning repository containing an S3 read-only permissions policy and a role trust policy.

## Files
- `s3-read-only-policy.json`: example permissions policy.
- `trust-policy.json`: example role trust relationship.

## Review workflow
Inspect principals, actions, resources and conditions before deployment. Replace placeholders with authorized lab resources. Use IAM Access Analyzer policy validation and test expected allow and deny scenarios in an isolated account.

A trust policy controls who may assume a role; a permissions policy controls what the role may do. Neither example has been deployed or validated against a live AWS account.

## Scope
Educational configuration examples, not a production cloud security baseline.
