# 🔐 AWS IAM — Complete Learning Guide
### From Overview to Advanced with Real Examples

---

## 📌 Table of Contents

1. [Overview](#1-overview)
2. [Core Concepts](#2-core-concepts)
3. [Getting Started — Basics](#3-getting-started--basics)
4. [IAM Policies — Deep Dive](#4-iam-policies--deep-dive)
5. [IAM Roles](#5-iam-roles)
6. [Multi-Factor Authentication (MFA)](#6-multi-factor-authentication-mfa)
7. [IAM Best Practices — Security Hardening](#7-iam-best-practices--security-hardening)
8. [Advanced Features](#8-advanced-features)
9. [Real-World Example — Full Production Setup](#9-real-world-example--full-production-setup)
10. [Auditing & Compliance](#10-auditing--compliance)
11. [Best Practices Summary](#11-best-practices-summary)
12. [Quick Reference Cheat Sheet](#12-quick-reference-cheat-sheet)

---

## 1. Overview

### What is AWS IAM?

**AWS Identity and Access Management (IAM)** is the service that controls **who** can do **what** in your AWS account. Every API call made to AWS goes through IAM for authentication and authorization.

```
Every AWS action follows this flow:

  User / Service / App
         │
         ▼
  ┌─────────────────┐
  │   Who are you?  │  ← Authentication (identity)
  │   (IAM Identity)│
  └────────┬────────┘
           │
           ▼
  ┌──────────────────────┐
  │ Are you allowed to   │  ← Authorization (IAM Policy)
  │ do this action on    │
  │ this resource?       │
  └──────────┬───────────┘
             │
      ┌──────┴──────┐
      │             │
    ALLOW         DENY
      │
      ▼
   AWS Service
  (S3, EC2, RDS...)
```

### Why IAM Matters

Without proper IAM configuration:
- A compromised credential could delete your entire AWS infrastructure
- Developers might accidentally access production databases
- Third-party services could have more access than necessary
- You have no audit trail of who did what

With IAM:
```
✅ Least privilege access     — each identity gets only what it needs
✅ Fine-grained permissions   — control per action, per resource
✅ No shared credentials      — each user/service has its own identity
✅ Temporary credentials      — roles issue short-lived tokens
✅ Complete audit trail       — CloudTrail logs every IAM action
✅ Free service               — no cost for IAM itself
```

### IAM is Global

IAM is a **global service** — users, groups, roles, and policies you create are available in all AWS regions. There is no per-region IAM.

---

## 2. Core Concepts

### 2.1 IAM Identities

```
IAM Identities (who can act):
├── Root User         → Full account owner, use only for billing/initial setup
├── IAM Users         → Long-term human or machine identities with credentials
├── IAM Groups        → Collection of users sharing the same permissions
├── IAM Roles         → Temporary identities assumed by users, services, or apps
└── Federated Users   → External identities (Google, GitHub, Active Directory)
```

### 2.2 IAM Policies

```
IAM Policies (what can be done):
├── Identity-based Policies  → Attached to users, groups, or roles
│   ├── AWS Managed          → Pre-built by AWS (e.g., AmazonS3ReadOnlyAccess)
│   ├── Customer Managed     → You create and manage
│   └── Inline               → Embedded directly in one identity (avoid)
│
├── Resource-based Policies  → Attached to resources (S3 bucket, KMS key)
│
├── Permission Boundaries    → Max permissions an identity can have
│
├── SCPs (Service Control)   → Org-level guardrails via AWS Organizations
│
└── Session Policies         → Passed at role assumption time
```

### 2.3 How IAM Evaluates Permissions

```
Evaluation Logic (in order):

1. Explicit DENY?          → DENY immediately (nothing overrides this)
2. SCP allows it?          → If SCP exists and doesn't allow → DENY
3. Resource policy allows? → ALLOW (cross-account requires both)
4. Permission boundary?    → Must be within boundary
5. Identity policy allows? → ALLOW
6. Default?                → IMPLICIT DENY

Key rule: Default is DENY. You must explicitly ALLOW.
          An explicit DENY always wins over any ALLOW.
```

### 2.4 The ARN (Amazon Resource Name)

Every AWS resource has a unique ARN. IAM policies use ARNs to specify resources:

```
Format:
arn:partition:service:region:account-id:resource

Examples:
arn:aws:iam::123456789012:user/john                   → IAM user
arn:aws:iam::123456789012:role/EC2-S3-Role            → IAM role
arn:aws:iam::123456789012:policy/MyCustomPolicy       → IAM policy
arn:aws:s3:::my-bucket                                → S3 bucket
arn:aws:s3:::my-bucket/*                              → All objects in bucket
arn:aws:ec2:ap-south-1:123456789012:instance/i-0abc  → EC2 instance
arn:aws:rds:ap-south-1:123456789012:db:my-prod-db    → RDS instance

Wildcards:
arn:aws:s3:::my-bucket/*         → all objects in bucket
arn:aws:ec2:*:*:instance/*       → all EC2 instances in all regions
arn:aws:iam::123456789012:user/* → all IAM users in account
```

---

## 3. Getting Started — Basics

### 3.1 Root User — First Steps

```
Root User:
  ✅ Use to: Create first IAM admin user, manage billing, close account
  ❌ Never use for: Day-to-day operations, programmatic access

First-time setup checklist:
  □ Enable MFA on root user
  □ Create an IAM admin user
  □ Lock away root credentials
  □ Never create access keys for root
```

### 3.2 Creating IAM Users (CLI)

```bash
# Create an IAM user
aws iam create-user --user-name john-developer

# Create login profile (console password)
aws iam create-login-profile \
    --user-name john-developer \
    --password 'TempPass123!' \
    --password-reset-required

# Create access keys (for programmatic access)
aws iam create-access-key --user-name john-developer
# Output: AccessKeyId + SecretAccessKey — save SecretAccessKey NOW, shown only once!

# List users
aws iam list-users --query 'Users[*].[UserName,UserId,CreateDate]' --output table

# Get user details
aws iam get-user --user-name john-developer

# Delete user (must remove access keys, policies, group memberships first)
aws iam delete-login-profile --user-name john-developer
aws iam delete-access-key --user-name john-developer --access-key-id AKIAIOSFODNN7EXAMPLE
aws iam delete-user --user-name john-developer
```

### 3.3 Creating IAM Groups

```bash
# Create groups
aws iam create-group --group-name Developers
aws iam create-group --group-name DevOps
aws iam create-group --group-name ReadOnly

# Add user to group
aws iam add-user-to-group --user-name john-developer --group-name Developers

# Attach managed policy to group
aws iam attach-group-policy \
    --group-name Developers \
    --policy-arn arn:aws:iam::aws:policy/PowerUserAccess

# List groups and their policies
aws iam list-groups
aws iam list-attached-group-policies --group-name Developers

# Remove user from group
aws iam remove-user-from-group --user-name john-developer --group-name Developers

# Delete group
aws iam delete-group --group-name OldGroup
```

### 3.4 Managing with Python (Boto3)

```python
import boto3
import json

iam = boto3.client('iam')

# ── CREATE USER ────────────────────────────────────────────
iam.create_user(
    UserName='jane-analyst',
    Tags=[
        {'Key': 'Team', 'Value': 'Data'},
        {'Key': 'Env',  'Value': 'production'}
    ]
)

# ── CREATE GROUP AND ADD USER ──────────────────────────────
iam.create_group(GroupName='DataAnalysts')

iam.add_user_to_group(
    GroupName='DataAnalysts',
    UserName='jane-analyst'
)

# ── ATTACH POLICY TO GROUP ─────────────────────────────────
iam.attach_group_policy(
    GroupName='DataAnalysts',
    PolicyArn='arn:aws:iam::aws:policy/AmazonAthenaFullAccess'
)

# ── CREATE ACCESS KEYS ─────────────────────────────────────
response = iam.create_access_key(UserName='jane-analyst')
key = response['AccessKey']
print(f"Access Key ID: {key['AccessKeyId']}")
print(f"Secret Key:    {key['SecretAccessKey']}")   # Save this!

# ── LIST ALL USERS WITH LAST ACTIVITY ─────────────────────
paginator = iam.get_paginator('list_users')
for page in paginator.paginate():
    for user in page['Users']:
        print(f"{user['UserName']:30} Created: {user['CreateDate'].strftime('%Y-%m-%d')}")

# ── GET USER PERMISSIONS (simulate) ───────────────────────
response = iam.simulate_principal_policy(
    PolicySourceArn='arn:aws:iam::123456789012:user/jane-analyst',
    ActionNames=['s3:GetObject', 's3:PutObject', 'ec2:TerminateInstances'],
    ResourceArns=['arn:aws:s3:::my-bucket/*']
)
for result in response['EvaluationResults']:
    print(f"{result['EvalActionName']:40} → {result['EvalDecision']}")
```

---

## 4. IAM Policies — Deep Dive

### 4.1 Policy Structure

Every IAM policy is a **JSON document** with this structure:

```json
{
  "Version": "2012-10-17",          ← Always use this version
  "Statement": [                    ← Array of permission rules
    {
      "Sid": "AllowS3Read",         ← Optional: Statement ID (label)
      "Effect": "Allow",            ← "Allow" or "Deny"
      "Principal": "*",             ← Who (only in resource-based policies)
      "Action": [                   ← What actions
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [                 ← Which resources
        "arn:aws:s3:::my-bucket",
        "arn:aws:s3:::my-bucket/*"
      ],
      "Condition": {                ← Optional: conditions
        "StringEquals": {
          "aws:RequestedRegion": "ap-south-1"
        }
      }
    }
  ]
}
```

### 4.2 Common Policy Examples

**S3 Full Access to specific bucket:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListBucketContents",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::my-app-bucket"
    },
    {
      "Sid": "ReadWriteObjects",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject"
      ],
      "Resource": "arn:aws:s3:::my-app-bucket/*"
    }
  ]
}
```

**EC2 Read-Only in specific region:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:Describe*",
        "ec2:Get*",
        "ec2:List*"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:RequestedRegion": "ap-south-1"
        }
      }
    }
  ]
}
```

**Allow user to manage only their own credentials:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowSelfManagement",
      "Effect": "Allow",
      "Action": [
        "iam:ChangePassword",
        "iam:CreateAccessKey",
        "iam:DeleteAccessKey",
        "iam:GetUser",
        "iam:ListAccessKeys",
        "iam:UpdateAccessKey",
        "iam:CreateVirtualMFADevice",
        "iam:EnableMFADevice",
        "iam:GetMFADevice"
      ],
      "Resource": "arn:aws:iam::*:user/${aws:username}"
    }
  ]
}
```

**Deny everything outside a specific region:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyOutsideRegion",
      "Effect": "Deny",
      "NotAction": [
        "iam:*",
        "sts:*",
        "cloudfront:*",
        "route53:*",
        "support:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": [
            "ap-south-1",
            "us-east-1"
          ]
        }
      }
    }
  ]
}
```

**Require MFA for sensitive actions:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyWithoutMFA",
      "Effect": "Deny",
      "Action": [
        "ec2:StopInstances",
        "ec2:TerminateInstances",
        "rds:DeleteDBInstance",
        "s3:DeleteBucket"
      ],
      "Resource": "*",
      "Condition": {
        "BoolIfExists": {
          "aws:MultiFactorAuthPresent": "false"
        }
      }
    }
  ]
}
```

### 4.3 Creating and Attaching Policies (CLI)

```bash
# Create a custom managed policy
aws iam create-policy \
    --policy-name S3AppBucketPolicy \
    --description "Read/write access to app S3 bucket" \
    --policy-document file://s3-app-policy.json

# Output includes PolicyArn — save it!
# arn:aws:iam::123456789012:policy/S3AppBucketPolicy

# Attach to user
aws iam attach-user-policy \
    --user-name john-developer \
    --policy-arn arn:aws:iam::123456789012:policy/S3AppBucketPolicy

# Attach to group (preferred over per-user)
aws iam attach-group-policy \
    --group-name Developers \
    --policy-arn arn:aws:iam::123456789012:policy/S3AppBucketPolicy

# Attach to role
aws iam attach-role-policy \
    --role-name MyAppRole \
    --policy-arn arn:aws:iam::123456789012:policy/S3AppBucketPolicy

# List policies attached to a user
aws iam list-attached-user-policies --user-name john-developer

# Detach policy
aws iam detach-user-policy \
    --user-name john-developer \
    --policy-arn arn:aws:iam::123456789012:policy/S3AppBucketPolicy

# Create new version of a policy (keeps up to 5 versions)
aws iam create-policy-version \
    --policy-arn arn:aws:iam::123456789012:policy/S3AppBucketPolicy \
    --policy-document file://s3-app-policy-v2.json \
    --set-as-default

# Delete old policy version
aws iam delete-policy-version \
    --policy-arn arn:aws:iam::123456789012:policy/S3AppBucketPolicy \
    --version-id v1

# Delete policy (must detach from all identities first)
aws iam delete-policy \
    --policy-arn arn:aws:iam::123456789012:policy/S3AppBucketPolicy
```

### 4.4 Policy Conditions — Reference

Conditions are the most powerful part of IAM policies.

```json
// ── STRING CONDITIONS ─────────────────────────────────────
"Condition": {
    "StringEquals":        {"s3:prefix": "home/${aws:username}/"},
    "StringNotEquals":     {"aws:RequestedRegion": "us-east-1"},
    "StringLike":          {"s3:prefix": ["home/*", "shared/*"]},
    "StringNotLike":       {"aws:userid": "AROAXXXXXXX:*"}
}

// ── NUMERIC CONDITIONS ────────────────────────────────────
"Condition": {
    "NumericLessThan":     {"s3:max-keys": "10"},
    "NumericGreaterThan":  {"ec2:NewInstanceLimit": "5"}
}

// ── DATE CONDITIONS ───────────────────────────────────────
"Condition": {
    "DateLessThan":    {"aws:TokenIssueTime": "2024-12-31T23:59:59Z"},
    "DateGreaterThan": {"aws:CurrentTime": "2024-01-01T00:00:00Z"}
}

// ── BOOLEAN CONDITIONS ────────────────────────────────────
"Condition": {
    "Bool": {
        "aws:MultiFactorAuthPresent": "true",
        "aws:SecureTransport": "true"
    }
}

// ── IP CONDITIONS ─────────────────────────────────────────
"Condition": {
    "IpAddress": {
        "aws:SourceIp": ["203.0.113.0/24", "198.51.100.0/24"]
    },
    "NotIpAddress": {
        "aws:SourceIp": "10.0.0.0/8"
    }
}

// ── ARN CONDITIONS ────────────────────────────────────────
"Condition": {
    "ArnLike": {
        "aws:SourceArn": "arn:aws:s3:::my-bucket"
    },
    "ArnEquals": {
        "aws:PrincipalArn": "arn:aws:iam::123456789012:role/MyRole"
    }
}

// ── GLOBAL CONDITION KEYS ─────────────────────────────────
aws:username             → IAM username
aws:userid               → IAM user/role unique ID
aws:PrincipalArn         → ARN of the principal making the request
aws:RequestedRegion      → Region the API was called in
aws:CurrentTime          → Current date/time
aws:SecureTransport      → true if HTTPS, false if HTTP
aws:SourceIp             → Requester's IP address
aws:MultiFactorAuthPresent → true if MFA was used
aws:TokenIssueTime       → When the session token was issued
aws:PrincipalOrgID       → AWS Organization ID of the principal
```

---

## 5. IAM Roles

### 5.1 What is an IAM Role?

A **Role** is an IAM identity that can be **assumed temporarily** by:
- AWS services (EC2, Lambda, ECS)
- IAM users from same or different accounts
- Federated identities (SAML, OIDC, web identity)
- Applications

```
Role vs User:
┌────────────────────┬────────────────────┬────────────────────┐
│ Feature            │ IAM User           │ IAM Role           │
├────────────────────┼────────────────────┼────────────────────┤
│ Credentials        │ Long-term (key)    │ Temporary (token)  │
│ Identity           │ Permanent          │ Assumed on-demand  │
│ Best for           │ Humans (via console│ Services, apps     │
│                    │ or CLI)            │ cross-account      │
│ Credential rotation│ Manual             │ Automatic (~1 hr)  │
│ Multiple users?    │ One set of creds   │ Many can assume it │
└────────────────────┴────────────────────┴────────────────────┘
```

### 5.2 Role Components

```
IAM Role
├── Trust Policy     → WHO can assume this role
│   (who is the "principal" that can sts:AssumeRole)
│
└── Permission Policy → WHAT the role can do
    (same JSON policy structure as user policies)
```

### 5.3 Creating Roles

**Role for EC2 instance:**
```bash
# Step 1: Create trust policy (who can assume)
cat > ec2-trust.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF

# Step 2: Create the role
aws iam create-role \
    --role-name EC2-S3-ReadOnly-Role \
    --assume-role-policy-document file://ec2-trust.json \
    --description "Allows EC2 instances to read from S3"

# Step 3: Attach permissions
aws iam attach-role-policy \
    --role-name EC2-S3-ReadOnly-Role \
    --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

# Step 4: Create instance profile and attach role
aws iam create-instance-profile --instance-profile-name EC2-S3-ReadOnly-Profile
aws iam add-role-to-instance-profile \
    --instance-profile-name EC2-S3-ReadOnly-Profile \
    --role-name EC2-S3-ReadOnly-Role
```

**Role for Lambda:**
```bash
cat > lambda-trust.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"Service": "lambda.amazonaws.com"},
    "Action": "sts:AssumeRole"
  }]
}
EOF

aws iam create-role \
    --role-name Lambda-DynamoDB-Role \
    --assume-role-policy-document file://lambda-trust.json

aws iam attach-role-policy \
    --role-name Lambda-DynamoDB-Role \
    --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole

aws iam attach-role-policy \
    --role-name Lambda-DynamoDB-Role \
    --policy-arn arn:aws:iam::aws:policy/AmazonDynamoDBFullAccess
```

**Cross-Account Role (Account A trusts Account B):**
```bash
# In Account A (123456789012) — create role that Account B can assume
cat > cross-account-trust.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::987654321098:root"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "Bool": {"aws:MultiFactorAuthPresent": "true"}
      }
    }
  ]
}
EOF

aws iam create-role \
    --role-name CrossAccount-ReadOnly \
    --assume-role-policy-document file://cross-account-trust.json

aws iam attach-role-policy \
    --role-name CrossAccount-ReadOnly \
    --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess

# In Account B (987654321098) — allow users to assume Account A's role
cat > assume-role-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "sts:AssumeRole",
    "Resource": "arn:aws:iam::123456789012:role/CrossAccount-ReadOnly"
  }]
}
EOF

aws iam put-user-policy \
    --user-name ops-user \
    --policy-name AssumeAccountARole \
    --policy-document file://assume-role-policy.json
```

### 5.4 Assuming Roles

```bash
# Assume role via CLI
aws sts assume-role \
    --role-arn arn:aws:iam::123456789012:role/CrossAccount-ReadOnly \
    --role-session-name my-session \
    --duration-seconds 3600

# Output: Credentials (AccessKeyId, SecretAccessKey, SessionToken)

# Use temporary credentials
export AWS_ACCESS_KEY_ID=ASIA...
export AWS_SECRET_ACCESS_KEY=...
export AWS_SESSION_TOKEN=...

# Now all CLI commands use the assumed role
aws s3 ls   # runs as the assumed role

# Unset to go back to original credentials
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN
```

```python
import boto3

# Assume role programmatically
sts = boto3.client('sts')

response = sts.assume_role(
    RoleArn='arn:aws:iam::123456789012:role/CrossAccount-ReadOnly',
    RoleSessionName='my-app-session',
    DurationSeconds=3600
)

creds = response['Credentials']

# Create client with temporary credentials
s3 = boto3.client(
    's3',
    aws_access_key_id=creds['AccessKeyId'],
    aws_secret_access_key=creds['SecretAccessKey'],
    aws_session_token=creds['SessionToken']
)

buckets = s3.list_buckets()
print([b['Name'] for b in buckets['Buckets']])
```

---

## 6. Multi-Factor Authentication (MFA)

### 6.1 MFA Types

| Type | Description | Use Case |
|---|---|---|
| **Virtual MFA** | Authenticator app (Google Auth, Authy) | Most users |
| **Hardware TOTP** | Physical device (Gemalto) | High-security users |
| **FIDO Security Key** | USB/NFC key (YubiKey) | Highest security |
| **SMS MFA** | Text message code | Not recommended |

### 6.2 Enabling MFA (CLI)

```bash
# Create virtual MFA device
aws iam create-virtual-mfa-device \
    --virtual-mfa-device-name john-developer-mfa \
    --outfile /tmp/qr-code.png \
    --bootstrap-method QRCodePNG

# Scan QR code with authenticator app, then get two consecutive codes
# Enable MFA for user (provide two consecutive TOTP codes)
aws iam enable-mfa-device \
    --user-name john-developer \
    --serial-number arn:aws:iam::123456789012:mfa/john-developer-mfa \
    --authentication-code1 123456 \
    --authentication-code2 789012

# List MFA devices for a user
aws iam list-mfa-devices --user-name john-developer

# Deactivate MFA device
aws iam deactivate-mfa-device \
    --user-name john-developer \
    --serial-number arn:aws:iam::123456789012:mfa/john-developer-mfa

# Delete MFA device
aws iam delete-virtual-mfa-device \
    --serial-number arn:aws:iam::123456789012:mfa/john-developer-mfa
```

### 6.3 Enforcing MFA with Policy

Force users to use MFA before accessing any AWS resources:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowViewAccountInfo",
      "Effect": "Allow",
      "Action": [
        "iam:GetAccountPasswordPolicy",
        "iam:ListVirtualMFADevices"
      ],
      "Resource": "*"
    },
    {
      "Sid": "AllowManageOwnMFA",
      "Effect": "Allow",
      "Action": [
        "iam:CreateVirtualMFADevice",
        "iam:EnableMFADevice",
        "iam:GetUser",
        "iam:ListMFADevices",
        "iam:ResyncMFADevice"
      ],
      "Resource": [
        "arn:aws:iam::*:mfa/${aws:username}",
        "arn:aws:iam::*:user/${aws:username}"
      ]
    },
    {
      "Sid": "DenyAllExceptListedIfNoMFA",
      "Effect": "Deny",
      "NotAction": [
        "iam:CreateVirtualMFADevice",
        "iam:EnableMFADevice",
        "iam:GetUser",
        "iam:ListMFADevices",
        "iam:ResyncMFADevice",
        "sts:GetSessionToken"
      ],
      "Resource": "*",
      "Condition": {
        "BoolIfExists": {
          "aws:MultiFactorAuthPresent": "false"
        }
      }
    }
  ]
}
```

---

## 7. IAM Best Practices — Security Hardening

### 7.1 Password Policy

```bash
# Set strong account password policy
aws iam update-account-password-policy \
    --minimum-password-length 16 \
    --require-symbols \
    --require-numbers \
    --require-uppercase-characters \
    --require-lowercase-characters \
    --allow-users-to-change-password \
    --max-password-age 90 \
    --password-reuse-prevention 24 \
    --hard-expiry

# View current policy
aws iam get-account-password-policy
```

### 7.2 Access Key Rotation

```bash
# List all access keys for a user
aws iam list-access-keys --user-name john-developer

# Check last used date for each key
aws iam get-access-key-last-used \
    --access-key-id AKIAIOSFODNN7EXAMPLE

# Rotate: create new key first, update app, then deactivate old
aws iam create-access-key --user-name john-developer

# Deactivate old key (before deleting — to test nothing breaks)
aws iam update-access-key \
    --user-name john-developer \
    --access-key-id AKIAIOSFODNN7EXAMPLE \
    --status Inactive

# Delete old key once confirmed working
aws iam delete-access-key \
    --user-name john-developer \
    --access-key-id AKIAIOSFODNN7EXAMPLE
```

### 7.3 Permission Boundaries

**Permission Boundaries** define the maximum permissions an identity can have — even if policies grant more:

```bash
# Create a permission boundary policy
cat > dev-boundary.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:*",
        "dynamodb:*",
        "lambda:*",
        "cloudwatch:*",
        "logs:*"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Deny",
      "Action": [
        "iam:*",
        "organizations:*",
        "account:*"
      ],
      "Resource": "*"
    }
  ]
}
EOF

aws iam create-policy \
    --policy-name DeveloperBoundary \
    --policy-document file://dev-boundary.json

# Apply boundary when creating user
aws iam create-user \
    --user-name new-developer \
    --permissions-boundary arn:aws:iam::123456789012:policy/DeveloperBoundary

# Apply to existing user
aws iam put-user-permissions-boundary \
    --user-name existing-developer \
    --permissions-boundary arn:aws:iam::123456789012:policy/DeveloperBoundary
```

---

## 8. Advanced Features

### 8.1 AWS Organizations & Service Control Policies (SCPs)

**SCPs** are org-level guardrails that apply to all accounts in an Organizational Unit (OU):

```
AWS Organization:
├── Root
│   ├── Master Account (billing)
│   ├── OU: Production
│   │   ├── Account: prod-app
│   │   └── Account: prod-data
│   └── OU: Development
│       ├── Account: dev-app
│       └── Account: sandbox

SCP on "Development" OU → applies to ALL accounts inside
SCP is a maximum — it cannot grant permissions, only restrict
```

```json
// SCP: Deny creating resources outside approved regions
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyUnapprovedRegions",
      "Effect": "Deny",
      "NotAction": [
        "cloudfront:*",
        "iam:*",
        "route53:*",
        "support:*",
        "sts:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotIn": {
          "aws:RequestedRegion": [
            "ap-south-1",
            "us-east-1"
          ]
        }
      }
    }
  ]
}
```

```json
// SCP: Prevent disabling CloudTrail
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ProtectCloudTrail",
      "Effect": "Deny",
      "Action": [
        "cloudtrail:StopLogging",
        "cloudtrail:DeleteTrail",
        "cloudtrail:UpdateTrail"
      ],
      "Resource": "*"
    }
  ]
}
```

```bash
# Create and attach SCP
aws organizations create-policy \
    --name DenyUnapprovedRegions \
    --type SERVICE_CONTROL_POLICY \
    --content file://scp-regions.json

aws organizations attach-policy \
    --policy-id p-XXXXXXXXXX \
    --target-id ou-XXXXXXXX-XXXXXXXXXX
```

### 8.2 IAM Identity Center (SSO)

**IAM Identity Center** (formerly AWS SSO) provides centralized access to multiple AWS accounts and apps with a single sign-on.

```
Your Identity Provider (Okta, Azure AD, Google Workspace)
        │
        ▼ SAML/OIDC federation
IAM Identity Center
        │
        ├── AWS Account 1 (Production)    → Dev role, Admin role
        ├── AWS Account 2 (Staging)       → Dev role
        └── AWS Account 3 (Development)  → FullAccess role

Users log in once → access all permitted accounts/roles
No long-term IAM user keys needed!
```

### 8.3 OIDC Federation (GitHub Actions → AWS)

Allow GitHub Actions to assume AWS roles without storing credentials:

```bash
# Create OIDC Provider for GitHub
aws iam create-open-id-connect-provider \
    --url https://token.actions.githubusercontent.com \
    --client-id-list sts.amazonaws.com \
    --thumbprint-list 6938fd4d98bab03faadb97b34396831e3780aea1
```

```json
// Trust policy for GitHub Actions role
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "token.actions.githubusercontent.com:sub": "repo:MyOrg/MyRepo:*"
        }
      }
    }
  ]
}
```

```yaml
# .github/workflows/deploy.yml
name: Deploy to AWS
on:
  push:
    branches: [main]

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/GitHub-Deploy-Role
          aws-region: ap-south-1

      - name: Deploy to S3
        run: aws s3 sync ./dist s3://my-app-bucket/
```

### 8.4 Resource-Based Policies

Some AWS services support attaching policies directly to resources:

```json
// S3 Bucket Policy — allow another account to read
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowPartnerRead",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::987654321098:root"
      },
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::shared-data-bucket",
        "arn:aws:s3:::shared-data-bucket/*"
      ]
    }
  ]
}
```

```json
// KMS Key Policy — allow role to use key
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowKeyAdministration",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/KeyAdminRole"
      },
      "Action": ["kms:*"],
      "Resource": "*"
    },
    {
      "Sid": "AllowKeyUsage",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/AppRole"
      },
      "Action": ["kms:Decrypt", "kms:GenerateDataKey"],
      "Resource": "*"
    }
  ]
}
```

### 8.5 IAM Policy Simulator

Test policies before applying them:

```bash
# Simulate what a user can do
aws iam simulate-principal-policy \
    --policy-source-arn arn:aws:iam::123456789012:user/john-developer \
    --action-names s3:GetObject s3:PutObject ec2:TerminateInstances \
    --resource-arns arn:aws:s3:::my-bucket/* \
    --query 'EvaluationResults[*].[EvalActionName,EvalDecision]' \
    --output table

# Simulate a specific policy document
aws iam simulate-custom-policy \
    --policy-input-list file://my-policy.json \
    --action-names s3:DeleteBucket \
    --resource-arns arn:aws:s3:::critical-bucket \
    --query 'EvaluationResults[*].[EvalActionName,EvalDecision]'
```

---

## 9. Real-World Example — Full Production Setup

### 🏗️ Project: Multi-Team SaaS Platform IAM Architecture

**Scenario:** A SaaS company with Dev, DevOps, Data, and Security teams, multiple environments, and several AWS services.

```
IAM Structure:
├── Groups
│   ├── Developers       → deploy apps, read logs, no prod DB
│   ├── DevOps           → full infra, restricted IAM
│   ├── DataAnalysts     → read-only data lake, Athena
│   └── SecurityAuditors → read-only everything, CloudTrail
│
├── Roles (for services)
│   ├── EC2-AppRole           → S3 read, SSM, CloudWatch
│   ├── Lambda-ProcessorRole  → DynamoDB, S3, SNS
│   ├── ECS-TaskRole          → Secrets Manager, S3
│   ├── GitHub-DeployRole     → S3, ECR, ECS deploy only
│   └── CrossAccount-MonitorRole → read-only from audit account
│
└── Policies (custom)
    ├── DeveloperPolicy       → S3, Lambda, CloudWatch, no delete in prod
    ├── DataLakeReadPolicy    → S3 data lake read, Athena, Glue read
    ├── DeploymentPolicy      → S3, ECR push, ECS update only
    └── SecurityAuditPolicy   → All:Describe/List/Get, CloudTrail
```

### Complete Terraform IAM Setup

```hcl
# iam.tf — Production IAM with Terraform

# ── DEVELOPER GROUP & POLICY ───────────────────────────────
resource "aws_iam_group" "developers" {
  name = "Developers"
}

resource "aws_iam_policy" "developer" {
  name        = "DeveloperPolicy"
  description = "Policy for developers — app deploy, no prod delete"

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid    = "AllowS3AppBuckets"
        Effect = "Allow"
        Action = ["s3:GetObject", "s3:PutObject", "s3:ListBucket"]
        Resource = [
          "arn:aws:s3:::${var.app_bucket}",
          "arn:aws:s3:::${var.app_bucket}/*"
        ]
      },
      {
        Sid    = "AllowLambdaDeploy"
        Effect = "Allow"
        Action = [
          "lambda:UpdateFunctionCode",
          "lambda:UpdateFunctionConfiguration",
          "lambda:GetFunction",
          "lambda:InvokeFunction",
          "lambda:ListFunctions"
        ]
        Resource = "arn:aws:lambda:${var.region}:${var.account_id}:function:*"
      },
      {
        Sid    = "AllowCloudWatchRead"
        Effect = "Allow"
        Action = [
          "cloudwatch:GetMetricData",
          "cloudwatch:DescribeAlarms",
          "logs:GetLogEvents",
          "logs:FilterLogEvents",
          "logs:DescribeLogGroups"
        ]
        Resource = "*"
      },
      {
        Sid    = "DenyProdDeletes"
        Effect = "Deny"
        Action = [
          "s3:DeleteObject",
          "lambda:DeleteFunction",
          "ec2:TerminateInstances",
          "rds:DeleteDBInstance"
        ]
        Resource = "*"
        Condition = {
          StringEquals = {
            "aws:ResourceTag/Env" = "production"
          }
        }
      }
    ]
  })
}

resource "aws_iam_group_policy_attachment" "developer" {
  group      = aws_iam_group.developers.name
  policy_arn = aws_iam_policy.developer.arn
}

# ── EC2 APP ROLE ───────────────────────────────────────────
resource "aws_iam_role" "ec2_app" {
  name = "EC2-AppRole"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })

  tags = { Name = "EC2-AppRole", Env = "production" }
}

resource "aws_iam_role_policy" "ec2_app_s3" {
  name = "EC2-S3-Access"
  role = aws_iam_role.ec2_app.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect   = "Allow"
        Action   = ["s3:GetObject", "s3:ListBucket"]
        Resource = [
          "arn:aws:s3:::${var.app_bucket}",
          "arn:aws:s3:::${var.app_bucket}/*"
        ]
      }
    ]
  })
}

resource "aws_iam_role_policy_attachment" "ec2_ssm" {
  role       = aws_iam_role.ec2_app.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
}

resource "aws_iam_role_policy_attachment" "ec2_cloudwatch" {
  role       = aws_iam_role.ec2_app.name
  policy_arn = "arn:aws:iam::aws:policy/CloudWatchAgentServerPolicy"
}

resource "aws_iam_instance_profile" "ec2_app" {
  name = "EC2-AppProfile"
  role = aws_iam_role.ec2_app.name
}

# ── GITHUB ACTIONS DEPLOY ROLE ─────────────────────────────
resource "aws_iam_openid_connect_provider" "github" {
  url             = "https://token.actions.githubusercontent.com"
  client_id_list  = ["sts.amazonaws.com"]
  thumbprint_list = ["6938fd4d98bab03faadb97b34396831e3780aea1"]
}

resource "aws_iam_role" "github_deploy" {
  name = "GitHub-DeployRole"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = {
        Federated = aws_iam_openid_connect_provider.github.arn
      }
      Action = "sts:AssumeRoleWithWebIdentity"
      Condition = {
        StringEquals = {
          "token.actions.githubusercontent.com:aud" = "sts.amazonaws.com"
        }
        StringLike = {
          "token.actions.githubusercontent.com:sub" = "repo:${var.github_org}/${var.github_repo}:ref:refs/heads/main"
        }
      }
    }]
  })
}

resource "aws_iam_role_policy" "github_deploy" {
  name = "GitHub-DeployPermissions"
  role = aws_iam_role.github_deploy.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect   = "Allow"
        Action   = ["s3:PutObject", "s3:DeleteObject", "s3:ListBucket"]
        Resource = [
          "arn:aws:s3:::${var.app_bucket}",
          "arn:aws:s3:::${var.app_bucket}/*"
        ]
      },
      {
        Effect   = "Allow"
        Action   = ["ecr:GetAuthorizationToken"]
        Resource = "*"
      },
      {
        Effect = "Allow"
        Action = [
          "ecr:BatchCheckLayerAvailability",
          "ecr:InitiateLayerUpload",
          "ecr:UploadLayerPart",
          "ecr:CompleteLayerUpload",
          "ecr:PutImage"
        ]
        Resource = "arn:aws:ecr:${var.region}:${var.account_id}:repository/${var.ecr_repo}"
      },
      {
        Effect   = "Allow"
        Action   = ["ecs:UpdateService", "ecs:DescribeServices"]
        Resource = "arn:aws:ecs:${var.region}:${var.account_id}:service/${var.ecs_cluster}/*"
      }
    ]
  })
}

# ── OUTPUTS ────────────────────────────────────────────────
output "ec2_instance_profile_name" { value = aws_iam_instance_profile.ec2_app.name }
output "github_role_arn"           { value = aws_iam_role.github_deploy.arn }
```

---

## 10. Auditing & Compliance

### 10.1 IAM Credential Report

Get a full audit of all IAM users and credential status:

```bash
# Generate report
aws iam generate-credential-report

# Download report (CSV)
aws iam get-credential-report \
    --query 'Content' \
    --output text | base64 -d > credential-report.csv

# Columns include:
# user, arn, user_creation_time, password_enabled, password_last_used,
# password_last_changed, mfa_active,
# access_key_1_active, access_key_1_last_used_date,
# access_key_2_active, access_key_2_last_used_date
```

### 10.2 IAM Access Analyzer

Automatically detect resources shared with external entities:

```bash
# Create analyzer for current account/region
aws accessanalyzer create-analyzer \
    --analyzer-name prod-analyzer \
    --type ACCOUNT

# List findings (externally accessible resources)
aws accessanalyzer list-findings \
    --analyzer-arn arn:aws:access-analyzer:ap-south-1:123456789012:analyzer/prod-analyzer \
    --query 'findings[*].[resource,resourceType,condition]' \
    --output table

# Archive a finding (mark as accepted/known)
aws accessanalyzer update-findings \
    --analyzer-arn arn:aws:access-analyzer:... \
    --ids finding-id-1 \
    --status ARCHIVED
```

### 10.3 CloudTrail — Audit All IAM Actions

```bash
# Create CloudTrail for all management events
aws cloudtrail create-trail \
    --name prod-audit-trail \
    --s3-bucket-name my-cloudtrail-logs \
    --include-global-service-events \
    --is-multi-region-trail \
    --enable-log-file-validation

aws cloudtrail start-logging --name prod-audit-trail

# Query IAM events with CloudWatch Insights
aws logs start-query \
    --log-group-name CloudTrail/DefaultLogGroup \
    --start-time $(date -d '24 hours ago' +%s) \
    --end-time $(date +%s) \
    --query-string 'fields @timestamp, userIdentity.userName, eventName, sourceIPAddress
    | filter eventSource = "iam.amazonaws.com"
    | sort @timestamp desc
    | limit 100'
```

### 10.4 Detect Unused Access

```python
import boto3
from datetime import datetime, timezone, timedelta

iam = boto3.client('iam')

def find_stale_access_keys(days_threshold=90):
    """Find access keys not used in N days."""
    stale = []
    paginator = iam.get_paginator('list_users')

    for page in paginator.paginate():
        for user in page['Users']:
            keys = iam.list_access_keys(UserName=user['UserName'])['AccessKeyMetadata']
            for key in keys:
                if key['Status'] != 'Active':
                    continue
                last_used = iam.get_access_key_last_used(
                    AccessKeyId=key['AccessKeyId']
                )['AccessKeyLastUsed']
                used_date = last_used.get('LastUsedDate')
                if used_date:
                    days_ago = (datetime.now(timezone.utc) - used_date).days
                    if days_ago > days_threshold:
                        stale.append({
                            'User': user['UserName'],
                            'KeyId': key['AccessKeyId'],
                            'DaysUnused': days_ago
                        })
                else:
                    stale.append({
                        'User': user['UserName'],
                        'KeyId': key['AccessKeyId'],
                        'DaysUnused': 'Never used'
                    })
    return stale

stale_keys = find_stale_access_keys(90)
for item in stale_keys:
    print(f"⚠️  {item['User']:30} Key: {item['KeyId']}  Unused: {item['DaysUnused']} days")
```

---

## 11. Best Practices Summary

### ✅ Identity
- **Lock root user** — enable MFA, never create access keys for root
- **Create individual IAM users** — never share credentials
- **Use IAM Identity Center** (SSO) for human access at scale
- **Prefer roles over users** for services and applications
- **Use OIDC federation** for CI/CD (GitHub Actions, GitLab) — no stored secrets

### ✅ Permissions
- **Least privilege** — grant only what is needed, nothing more
- **Use groups** — assign policies to groups, add users to groups
- **Prefer managed policies** over inline policies
- **Use permission boundaries** for developer self-service scenarios
- **Regularly review and remove** unused permissions

### ✅ Credentials
- **Enable MFA** for all human users, especially admins
- **Rotate access keys** every 90 days — automate this
- **Delete unused access keys** — check credential report regularly
- **Never embed credentials** in code, AMIs, containers, or repos
- **Use AWS Secrets Manager** for application secrets
- **Use instance roles / task roles** — credentials auto-rotate

### ✅ Monitoring & Compliance
- **Enable CloudTrail** in all regions — log all management events
- **Enable IAM Access Analyzer** — detect unintended external access
- **Use AWS Config** — track IAM configuration changes
- **Set up Security Hub** — centralized security findings
- **Run credential reports** weekly — find stale/unused accounts
- **Use SCPs** in AWS Organizations to enforce org-wide guardrails

---

## 12. Quick Reference Cheat Sheet

```bash
# ── USERS ─────────────────────────────────────────────────
aws iam create-user --user-name alice
aws iam delete-user --user-name alice
aws iam list-users
aws iam get-user --user-name alice
aws iam create-login-profile --user-name alice --password 'Pass123!' --password-reset-required
aws iam delete-login-profile --user-name alice
aws iam update-login-profile --user-name alice --password 'NewPass456!'

# ── ACCESS KEYS ───────────────────────────────────────────
aws iam create-access-key --user-name alice
aws iam list-access-keys --user-name alice
aws iam update-access-key --user-name alice --access-key-id AKIA... --status Inactive
aws iam delete-access-key --user-name alice --access-key-id AKIA...
aws iam get-access-key-last-used --access-key-id AKIA...

# ── GROUPS ────────────────────────────────────────────────
aws iam create-group --group-name Developers
aws iam delete-group --group-name Developers
aws iam list-groups
aws iam add-user-to-group --user-name alice --group-name Developers
aws iam remove-user-from-group --user-name alice --group-name Developers
aws iam list-groups-for-user --user-name alice

# ── POLICIES ──────────────────────────────────────────────
aws iam create-policy --policy-name MyPolicy --policy-document file://policy.json
aws iam delete-policy --policy-arn arn:aws:iam::123456:policy/MyPolicy
aws iam list-policies --scope Local    # only your custom policies
aws iam get-policy --policy-arn arn:...
aws iam get-policy-version --policy-arn arn:... --version-id v1
aws iam attach-user-policy  --user-name alice  --policy-arn arn:...
aws iam attach-group-policy --group-name Devs  --policy-arn arn:...
aws iam attach-role-policy  --role-name MyRole --policy-arn arn:...
aws iam detach-user-policy  --user-name alice  --policy-arn arn:...
aws iam list-attached-user-policies --user-name alice
aws iam list-attached-role-policies --role-name MyRole

# ── ROLES ─────────────────────────────────────────────────
aws iam create-role --role-name MyRole --assume-role-policy-document file://trust.json
aws iam delete-role --role-name MyRole
aws iam list-roles
aws iam get-role --role-name MyRole
aws iam update-assume-role-policy --role-name MyRole --policy-document file://new-trust.json

# ── STS (ASSUME ROLE) ─────────────────────────────────────
aws sts get-caller-identity                        # who am I right now?
aws sts assume-role --role-arn arn:... --role-session-name my-session
aws sts get-session-token --duration-seconds 3600  # get temp credentials with MFA

# ── MFA ───────────────────────────────────────────────────
aws iam list-mfa-devices --user-name alice
aws iam enable-mfa-device --user-name alice --serial-number arn:... --authentication-code1 123456 --authentication-code2 789012
aws iam deactivate-mfa-device --user-name alice --serial-number arn:...

# ── AUDIT ─────────────────────────────────────────────────
aws iam generate-credential-report
aws iam get-credential-report --query 'Content' --output text | base64 -d
aws iam simulate-principal-policy --policy-source-arn arn:...user/alice --action-names s3:GetObject --resource-arns arn:aws:s3:::my-bucket/*
aws iam get-account-authorization-details   # full account IAM dump
aws iam list-account-aliases
```

---

## Summary

```
IAM Learning Path:
┌────────────────────────────────────────────────────────────────────────┐
│  BASICS        → Users, Groups, Access Keys, Console login             │
│  POLICIES      → JSON structure, Allow/Deny, Conditions, Wildcards     │
│  ROLES         → Service roles, Cross-account, Trust policies          │
│  MFA           → Virtual MFA, enforce via policy, STS tokens           │
│  HARDENING     → Password policy, Key rotation, Permission Boundaries  │
│  ADVANCED      → SCPs, OIDC federation, Resource policies, Analyzer    │
│  PRODUCTION    → Full org IAM, GitHub OIDC, Terraform, auditing        │
│  COMPLIANCE    → Credential reports, CloudTrail, Access Analyzer       │
└────────────────────────────────────────────────────────────────────────┘

Golden Rules of IAM:
  1. Default is DENY — you must explicitly ALLOW
  2. Explicit DENY always wins
  3. Least privilege — grant only what's needed
  4. Use roles, not users, for services
  5. Never use root for daily work
  6. Enable MFA everywhere
  7. Rotate and audit credentials regularly
```

> **Next Steps:** Explore **AWS Cognito** (user authentication for your apps), **AWS KMS** (encryption key management tied to IAM), and **AWS Security Hub** (centralized security posture management using IAM findings).

---

*Document created for learning purposes. Always refer to the [official AWS IAM documentation](https://docs.aws.amazon.com/iam/) for the latest information.*
