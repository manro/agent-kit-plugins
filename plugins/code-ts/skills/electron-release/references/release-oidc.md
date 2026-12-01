# Cloud access for Electron releases

Details for [Electron Release](../SKILL.md).

Example order. [Packaging and signing](packaging.md), [Updates](updates.md),
[Release workflow](release-workflow.md), [OIDC](release-oidc.md).

## Contents

- [6. Cloud access without a stored key](#6-cloud-access-without-a-stored-key)

## 6. Cloud access without a stored key

The publish job asks GitHub for an OIDC token (`id-token: write`) and trades it for an hour as its
channel's role. The role trusts only jobs in its own environment, and may write only its channel's
folder, so a dev run can never write the feed every released app reads.

```hcl
# The roles a desktop release job assumes with GitHub's OIDC token, so the job holds no AWS key. One
# role per channel: each trusts only jobs in its own GitHub environment, and may write only its own
# channel's folder, so a dev run can never write the feed every released app reads.

variable "github_repository" {
  description = "owner/name of the repository whose release workflow assumes the roles"
  type        = string
}

variable "release_bucket" {
  description = "The bucket the apps read their updates from"
  type        = string
}

variable "release_prefix" {
  description = "The app's folder in the bucket, holding one folder per channel"
  type        = string
  default     = "desktop"
}

variable "channels" {
  description = "One role per release channel"
  type        = set(string)
  default     = ["dev", "prod"]
}

# created once per account: url https://token.actions.githubusercontent.com, audience sts.amazonaws.com
data "aws_iam_openid_connect_provider" "github_actions" {
  url = "https://token.actions.githubusercontent.com"
}

data "aws_iam_policy_document" "desktop_release_trust" {
  for_each = var.channels

  statement {
    effect  = "Allow"
    actions = ["sts:AssumeRoleWithWebIdentity"]

    principals {
      type        = "Federated"
      identifiers = [data.aws_iam_openid_connect_provider.github_actions.arn]
    }

    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:aud"
      values   = ["sts.amazonaws.com"]
    }

    # the environment, not the branch: the environment's own rules decide which branch may use it
    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:sub"
      values   = ["repo:${var.github_repository}:environment:desktop-${each.key}"]
    }
  }
}

resource "aws_iam_role" "desktop_release" {
  for_each = var.channels

  name                 = "desktop-release-${each.key}"
  assume_role_policy   = data.aws_iam_policy_document.desktop_release_trust[each.key].json
  max_session_duration = 3600
}

data "aws_iam_policy_document" "desktop_release_write" {
  for_each = var.channels

  statement {
    effect    = "Allow"
    actions   = ["s3:PutObject", "s3:AbortMultipartUpload"]
    resources = ["arn:aws:s3:::${var.release_bucket}/${var.release_prefix}/${each.key}/*"]
  }
}

resource "aws_iam_role_policy" "desktop_release_write" {
  for_each = var.channels

  name   = "desktop-release-write"
  role   = aws_iam_role.desktop_release[each.key].id
  policy = data.aws_iam_policy_document.desktop_release_write[each.key].json
}

output "role_arns" {
  description = "Each channel's role, for its GitHub environment's DESKTOP_AWS_ROLE_ARN"
  value       = { for channel, role in aws_iam_role.desktop_release : channel => role.arn }
}
```

- **The trust names the environment**, `repo:<owner>/<repo>:environment:desktop-<channel>`, not a
  branch: the environment's own branch rule decides who reaches it
  ([§ 5](release-workflow.md#5-the-release-workflow)), and a job that names no environment gets a
  different subject and is refused.
- **The audience is checked too** (`sts.amazonaws.com`); the account's GitHub OIDC provider is
  created once and shared by every role that trusts GitHub.
- **The role writes, and nothing else**: `s3:PutObject` overwrites the feed file, and
  `s3:AbortMultipartUpload` cleans up a large upload cut short. It cannot read, list, or delete.
- **The bucket lets anyone read the app's prefix and nobody list it**, so a missing feed answers
  403, which the gate reads as nothing published on a first release only. A bucket name with dots
  fails TLS at its `<bucket>.s3.<region>.amazonaws.com` address; the apps read through the CDN's
  host instead.

**Google Cloud Storage** in place of S3 follows `ci-cloud-oidc` (the `ci` plugin): the channel's
environment principal itself holds `roles/storage.objectUser` on the channel's folder and a
bucket-wide list role, with no service account and no key, and the publish job uploads with
`gcloud storage cp`, the feed last with `--cache-control=no-store`.
