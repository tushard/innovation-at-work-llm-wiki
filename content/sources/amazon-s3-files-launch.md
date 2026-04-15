---
title: "Amazon S3 Files"
type: source
created: 2026-04-15
updated: 2026-04-15
sources: [launching-s3-files-making-s3-buckets-acc-451812d8.md]
tags: [aws, s3, storage, file-system, cloud, nfs]
---

# Amazon S3 Files

New AWS feature that makes S3 buckets accessible as file systems, eliminating the traditional tradeoff between object storage durability and file system interactivity.

---

## What It Does

- Mounts any general-purpose S3 bucket as a native file system on EC2, ECS/EKS containers, or Lambda
- Supports all NFS v4.1+ operations (create, read, update, delete)
- Changes on the file system sync back to S3 automatically (within minutes)
- Changes to S3 objects visible in the file system within seconds (sometimes up to a minute)
- Multiple compute resources can attach simultaneously — no data duplication

## How It Works

- Built on Amazon EFS under the hood
- ~1ms latency for active data (high-performance storage tier)
- Intelligent pre-fetching for anticipated access patterns
- Byte-range reads transfer only requested bytes
- Large sequential reads served directly from S3 for throughput

## Setup (3 steps)

1. Create S3 file system (console, CLI, or IaC)
2. Discover mount target (auto-created in VPC)
3. Mount on EC2: `sudo mount -t s3files <fs-id>:/ /mount/point`

## Security

- IAM for access control (identity + resource policies)
- TLS 1.3 in transit, SSE-S3 or KMS at rest
- POSIX permissions (UID/GID stored as object metadata)
- Monitor via CloudWatch metrics + CloudTrail

## Best For

- Agentic AI systems using file-based Python libraries and shell scripts
- ML training pipelines needing shared dataset access
- Production apps requiring interactive, shared, hierarchical data access
- Workloads that previously needed to choose between S3 durability and file system interactivity

## When to Use Something Else

- On-premises NAS migration → Amazon FSx
- HPC/GPU clusters → FSx for Lustre
- Specific file system compatibility → FSx for NetApp ONTAP / OpenZFS / Windows File Server

## Availability

Available in all commercial AWS regions. Pricing: storage used + small file reads + write operations + S3 sync requests.

---

## Source

- **Author:** AWS (customer advocacy, developer tools)
- **Publication:** AWS Blog
- **URL:** https://aws.amazon.com/blogs/aws/launching-s3-files-making-s3-buckets-accessible-as-file-systems/
- **Fetched:** 2026-04-15

---

## Related Pages

- [[aws-s3-files]] — feature page *(candidate for creation)*
- [[glossary]] — NFS, S3, EFS
