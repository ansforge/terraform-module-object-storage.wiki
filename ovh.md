# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "ovh" {
  source = "git::https://github.com/ansforge/terraform-module-object-storage.git?ref=ovh/v1.0.1"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_ovh"></a> [ovh](#requirement\_ovh) | ~> 2.8.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_ovh"></a> [ovh](#provider\_ovh) | ~> 2.8.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [ovh_cloud_project_storage.bucket](https://registry.terraform.io/providers/ovh/ovh/latest/docs/resources/cloud_project_storage) | resource |
| [ovh_cloud_project_user.s3_user](https://registry.terraform.io/providers/ovh/ovh/latest/docs/resources/cloud_project_user) | resource |
| [ovh_cloud_project_user_s3_credential.s3_user_credentials](https://registry.terraform.io/providers/ovh/ovh/latest/docs/resources/cloud_project_user_s3_credential) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_ovh"></a> [ovh](#input\_ovh) | n/a | <pre>object({<br/>    endpoint   = string,<br/>    project_id = string<br/>  })</pre> | n/a | yes |
| <a name="input_s3"></a> [s3](#input\_s3) | n/a | <pre>object({<br/>    region             = string,<br/>    replica_region     = string<br/>    bucket_name        = string<br/>    enable_replication = bool<br/>    enable_versioning  = bool<br/>    enable_encryption  = bool<br/>  })</pre> | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_aws_access_key"></a> [aws\_access\_key](#output\_aws\_access\_key) | Access key ID for the S3 credential. |
| <a name="output_aws_secret_key"></a> [aws\_secret\_key](#output\_aws\_secret\_key) | Secret access key for the S3 credential. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.1` (2026-02-06)

- :twisted_rightwards_arrows:**[PR #2](https://github.com/ansforge/terraform-module-object-storage/pull/2)** - feat: refactor and improvements
- refactor: improve S3 user and credential management in Terraform configuration
- refactor: update S3 user description to include bucket name variable

## `v1.0.0` (2026-02-05)

- :twisted_rightwards_arrows:**[PR #1](https://github.com/ansforge/terraform-module-s3/pull/1)** - doc: suppression des commentaires