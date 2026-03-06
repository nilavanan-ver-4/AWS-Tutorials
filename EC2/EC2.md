# 🖥️ AWS EC2 — Complete Learning Guide
### From Overview to Advanced with Real Examples

---

## 📌 Table of Contents

1. [Overview](#1-overview)
2. [Core Concepts](#2-core-concepts)
3. [Getting Started — Basics](#3-getting-started--basics)
4. [Instance Types & Families](#4-instance-types--families)
5. [Storage — EBS, Instance Store & EFS](#5-storage--ebs-instance-store--efs)
6. [Networking & Elastic IPs](#6-networking--elastic-ips)
7. [Security Groups & Key Pairs](#7-security-groups--key-pairs)
8. [AMIs — Amazon Machine Images](#8-amis--amazon-machine-images)
9. [Auto Scaling & Load Balancing](#9-auto-scaling--load-balancing)
10. [Advanced Features](#10-advanced-features)
11. [Real-World Example — Full Production Setup](#11-real-world-example--full-production-setup)
12. [Best Practices](#12-best-practices)
13. [Pricing Summary](#13-pricing-summary)
14. [Quick Reference Cheat Sheet](#14-quick-reference-cheat-sheet)

---

## 1. Overview

### What is AWS EC2?

**Amazon Elastic Compute Cloud (EC2)** is a web service that provides resizable compute capacity in the cloud. In simple terms — it's a **virtual server** you can spin up in minutes.

```
Traditional Server (On-Premises):        AWS EC2:
─────────────────────────────────         ────────────
✗ Buy hardware (weeks/months)       →    ✅ Launch in minutes
✗ Fixed capacity — over/under        →    ✅ Scale up/down anytime
✗ Pay upfront regardless of use      →    ✅ Pay only for what you use
✗ Maintain physical hardware         →    ✅ AWS manages hardware
✗ Single data center                 →    ✅ 30+ global regions
✗ Manual disaster recovery           →    ✅ Multi-AZ built-in
```

### Key Characteristics

- **Elastic** — scale capacity up or down within minutes
- **Full control** — root/admin access to your instance
- **Flexible** — choose OS, CPU, RAM, storage, network
- **Integrated** — works natively with VPC, S3, RDS, IAM, etc.
- **Pay-as-you-go** — billed per second (minimum 60 seconds)

### Common Use Cases

| Use Case | Example |
|---|---|
| Web & App Servers | Host Node.js, Django, Spring Boot apps |
| Batch Processing | Data transformation, video encoding |
| Machine Learning | GPU instances for model training |
| High Performance Computing | Scientific simulations, genomics |
| Dev & Test Environments | Disposable environments on demand |
| Game Servers | Multiplayer backend servers |
| Database Servers | Self-managed MySQL, MongoDB |

---

## 2. Core Concepts

### 2.1 EC2 Instance

An **instance** is a virtual machine running on AWS infrastructure.

```
EC2 Instance
├── Instance ID      → i-0abc123def456789
├── Instance Type    → t3.medium (2 vCPU, 4 GB RAM)
├── AMI              → ami-0abcdef1234567890 (Ubuntu 22.04)
├── State            → running / stopped / terminated
├── Public IP        → 13.234.56.78  (changes on restart)
├── Private IP       → 10.0.1.25     (static within VPC)
├── Key Pair         → my-prod-key.pem (for SSH)
├── Security Group   → web-server-sg
├── IAM Role         → EC2-S3-Access-Role
├── EBS Volume       → vol-0abc (20 GB root)
└── Tags             → Name: web-server-01, Env: prod
```

### 2.2 Instance Lifecycle

```
         launch
            │
            ▼
        ┌────────┐   stop    ┌─────────┐
        │running │──────────►│ stopped │
        │        │◄──────────│         │
        └────────┘   start   └────┬────┘
            │                     │
            │ terminate            │ terminate
            ▼                     ▼
        ┌────────────────────────────┐
        │        terminated          │
        │  (cannot be restarted)     │
        └────────────────────────────┘

States:
  pending     → instance is starting up
  running     → instance is active and billed
  stopping    → instance is shutting down
  stopped     → instance is off (EBS persists, not billed for compute)
  terminated  → instance deleted (EBS deleted by default)
```

### 2.3 Regions and Availability Zones

```
AWS Global Infrastructure:
Region: ap-south-1 (Mumbai)
├── AZ: ap-south-1a
├── AZ: ap-south-1b
└── AZ: ap-south-1c

Best practice: spread instances across multiple AZs
for high availability.
```

### 2.4 Key Components at a Glance

| Component | Description |
|---|---|
| **AMI** | OS image used to launch the instance |
| **Instance Type** | CPU + RAM configuration |
| **EBS Volume** | Persistent block storage attached to instance |
| **Security Group** | Virtual firewall controlling traffic |
| **Key Pair** | SSH credentials to log in |
| **Elastic IP** | Static public IP address |
| **IAM Role** | Permissions the instance has to AWS services |
| **User Data** | Bootstrap script run on first launch |
| **Placement Group** | Physical placement strategy for instances |

---

## 3. Getting Started — Basics

### 3.1 Launching an Instance (AWS Console)

1. Go to **EC2 → Instances → Launch Instance**
2. **Name**: `my-web-server`
3. **AMI**: Ubuntu Server 22.04 LTS (Free tier eligible)
4. **Instance Type**: `t2.micro` (Free tier) or `t3.small`
5. **Key Pair**: Create new → `my-key-pair` → Download `.pem`
6. **Network**: Select your VPC and public subnet
7. **Auto-assign public IP**: Enable
8. **Security Group**: Allow SSH (22) and HTTP (80)
9. **Storage**: 8 GB gp3 (default)
10. Click **Launch Instance**

### 3.2 Launching via AWS CLI

```bash
# First configure AWS CLI
aws configure
# Enter: Access Key ID, Secret Access Key, Region, Output format

# Launch a basic EC2 instance
aws ec2 run-instances \
    --image-id ami-0f58b397bc5c1f2e8 \         # Ubuntu 22.04 in ap-south-1
    --instance-type t3.micro \
    --key-name my-key-pair \
    --security-group-ids sg-0abc123 \
    --subnet-id subnet-0abc123 \
    --associate-public-ip-address \
    --count 1 \
    --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=my-web-server},{Key=Env,Value=dev}]' \
    --user-data file://setup.sh

# Get instance details
aws ec2 describe-instances \
    --filters "Name=tag:Name,Values=my-web-server" \
    --query 'Reservations[*].Instances[*].[InstanceId,State.Name,PublicIpAddress,PrivateIpAddress]' \
    --output table

# Stop an instance
aws ec2 stop-instances --instance-ids i-0abc123def456789

# Start an instance
aws ec2 start-instances --instance-ids i-0abc123def456789

# Terminate an instance
aws ec2 terminate-instances --instance-ids i-0abc123def456789
```

### 3.3 Connecting to Your Instance

```bash
# SSH into Linux instance
chmod 400 my-key-pair.pem    # set correct permissions
ssh -i my-key-pair.pem ubuntu@13.234.56.78

# Use EC2 Instance Connect (browser-based SSH — no key needed)
aws ec2-instance-connect send-ssh-public-key \
    --instance-id i-0abc123 \
    --instance-os-user ubuntu \
    --ssh-public-key file://~/.ssh/id_rsa.pub

# Use SSM Session Manager (no SSH port needed — most secure)
aws ssm start-session --target i-0abc123def456789
```

### 3.4 User Data — Bootstrap Script

**User Data** is a script that runs automatically when an instance first launches.

```bash
#!/bin/bash
# user-data.sh — runs as root on first boot

# Update packages
apt-get update -y
apt-get upgrade -y

# Install Nginx
apt-get install -y nginx

# Start and enable Nginx
systemctl start nginx
systemctl enable nginx

# Install Node.js 20
curl -fsSL https://deb.nodesource.com/setup_20.x | bash -
apt-get install -y nodejs

# Install CloudWatch agent
wget https://s3.amazonaws.com/amazoncloudwatch-agent/ubuntu/amd64/latest/amazon-cloudwatch-agent.deb
dpkg -i amazon-cloudwatch-agent.deb

# Create a simple health-check endpoint
mkdir -p /var/www/html
echo '{"status":"healthy","server":"'"$(hostname)"'"}' > /var/www/html/health.json

# Signal that setup is complete (if using cfn-signal)
echo "Bootstrap complete at $(date)" >> /var/log/user-data.log
```

```bash
# Pass user data when launching
aws ec2 run-instances \
    --image-id ami-0f58b397bc5c1f2e8 \
    --instance-type t3.micro \
    --key-name my-key-pair \
    --user-data file://user-data.sh \
    --security-group-ids sg-0abc123 \
    --subnet-id subnet-0abc123

# View user data logs on instance
sudo cat /var/log/cloud-init-output.log
```

### 3.5 Managing Instances with Python (Boto3)

```python
import boto3

ec2 = boto3.client('ec2', region_name='ap-south-1')
ec2_resource = boto3.resource('ec2', region_name='ap-south-1')

# ── LAUNCH INSTANCE ────────────────────────────────────────
response = ec2.run_instances(
    ImageId='ami-0f58b397bc5c1f2e8',
    InstanceType='t3.micro',
    KeyName='my-key-pair',
    MinCount=1,
    MaxCount=1,
    SecurityGroupIds=['sg-0abc123'],
    SubnetId='subnet-0abc123',
    IamInstanceProfile={'Name': 'EC2-SSM-Role'},
    TagSpecifications=[{
        'ResourceType': 'instance',
        'Tags': [
            {'Key': 'Name', 'Value': 'my-web-server'},
            {'Key': 'Env',  'Value': 'production'}
        ]
    }],
    UserData="""#!/bin/bash
apt-get update -y
apt-get install -y nginx
systemctl start nginx
"""
)

instance_id = response['Instances'][0]['InstanceId']
print(f"Launched: {instance_id}")

# ── WAIT UNTIL RUNNING ─────────────────────────────────────
waiter = ec2.get_waiter('instance_running')
waiter.wait(InstanceIds=[instance_id])
print("Instance is running!")

# ── GET INSTANCE INFO ──────────────────────────────────────
instance = ec2_resource.Instance(instance_id)
print(f"Public IP:  {instance.public_ip_address}")
print(f"Private IP: {instance.private_ip_address}")
print(f"State:      {instance.state['Name']}")

# ── STOP / START / TERMINATE ───────────────────────────────
ec2.stop_instances(InstanceIds=[instance_id])
ec2.start_instances(InstanceIds=[instance_id])
ec2.terminate_instances(InstanceIds=[instance_id])

# ── LIST ALL RUNNING INSTANCES ─────────────────────────────
response = ec2.describe_instances(
    Filters=[{'Name': 'instance-state-name', 'Values': ['running']}]
)
for reservation in response['Reservations']:
    for inst in reservation['Instances']:
        name = next((t['Value'] for t in inst.get('Tags', []) if t['Key'] == 'Name'), 'N/A')
        print(f"{inst['InstanceId']} | {inst['InstanceType']} | {inst.get('PublicIpAddress','N/A')} | {name}")
```

---

## 4. Instance Types & Families

### 4.1 Naming Convention

```
Instance type:  c6g.2xlarge
                │ │ │
                │ │ └── Size: nano, micro, small, medium, large,
                │ │           xlarge, 2xlarge, ... 48xlarge
                │ └──── Generation: 6 (higher = newer/better)
                └────── Family: c = compute optimized

Processor suffix:
  (none) = Intel
  a      = AMD EPYC
  g      = AWS Graviton (ARM) — best price/performance
  i      = Intel Ice Lake
```

### 4.2 Instance Families

| Family | Optimized For | Examples | Use Cases |
|---|---|---|---|
| **t** (Burstable) | Baseline CPU with burst | t3.micro, t4g.small | Dev/test, low-traffic apps |
| **m** (General) | Balanced CPU/RAM | m5.large, m6g.xlarge | App servers, microservices |
| **c** (Compute) | High CPU | c5.xlarge, c6g.2xlarge | Video encoding, batch, gaming |
| **r** (Memory) | High RAM | r5.large, r6g.2xlarge | In-memory DBs, caches, analytics |
| **x** (Extreme Memory) | Huge RAM | x2gd.8xlarge | SAP HANA, Oracle DB |
| **i** (Storage) | NVMe SSD | i3.large, i3en.2xlarge | NoSQL, data warehouses |
| **p** (GPU) | NVIDIA GPU | p3.2xlarge, p4d.24xlarge | ML training, deep learning |
| **g** (GPU) | Cost-effective GPU | g4dn.xlarge, g5.xlarge | ML inference, graphics |
| **inf** (Inferentia) | ML inference | inf1.xlarge | Low-cost ML inference |
| **hpc** (HPC) | High-perf networking | hpc6a.48xlarge | Scientific simulation |

### 4.3 Choosing the Right Type

```
I need a cheap instance for testing         → t3.micro / t4g.micro
I'm running a standard web app              → t3.medium / m5.large
My app is CPU-bound (video, batch)          → c5.xlarge / c6g.xlarge
I'm running Redis / in-memory processing    → r5.large / r6g.large
I'm training an ML model                    → p3.2xlarge / g4dn.xlarge
I want best price/performance (ARM ok)      → t4g / m6g / c6g / r6g (Graviton)
```

### 4.4 Changing Instance Type

```bash
# Stop instance first
aws ec2 stop-instances --instance-ids i-0abc123

# Wait until stopped
aws ec2 wait instance-stopped --instance-ids i-0abc123

# Change type
aws ec2 modify-instance-attribute \
    --instance-id i-0abc123 \
    --instance-type '{"Value": "m5.xlarge"}'

# Restart
aws ec2 start-instances --instance-ids i-0abc123
```

---

## 5. Storage — EBS, Instance Store & EFS

### 5.1 EBS (Elastic Block Store)

**EBS** is persistent block storage that survives instance stop/start. It's like a virtual hard drive attached to your EC2.

```
EC2 Instance
├── Root Volume (EBS)  →  /dev/xvda  →  OS + app
├── Data Volume (EBS)  →  /dev/xvdb  →  database files
└── Log Volume  (EBS)  →  /dev/xvdc  →  application logs
```

**EBS Volume Types:**

| Type | IOPS | Throughput | Use Case | Cost |
|---|---|---|---|---|
| **gp3** | 3,000–16,000 | 125–1,000 MB/s | General purpose — recommended | $ |
| **gp2** | 3 IOPS/GB, burst 3000 | 128–250 MB/s | Legacy general purpose | $ |
| **io2 Block Express** | Up to 256,000 | 4,000 MB/s | Critical DBs, SAP | $$$ |
| **io1** | Up to 64,000 | 1,000 MB/s | High-perf databases | $$$ |
| **st1** (Throughput HDD) | 500 | 500 MB/s | Big data, log processing | $ |
| **sc1** (Cold HDD) | 250 | 250 MB/s | Infrequent access | $ (cheapest) |

```bash
# Create EBS volume
aws ec2 create-volume \
    --availability-zone ap-south-1a \
    --size 100 \
    --volume-type gp3 \
    --iops 6000 \
    --throughput 250 \
    --encrypted \
    --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=data-volume}]'

# Attach volume to instance
aws ec2 attach-volume \
    --volume-id vol-0abc123 \
    --instance-id i-0abc123 \
    --device /dev/xvdb

# On the instance: format and mount
sudo mkfs.ext4 /dev/xvdb
sudo mkdir /data
sudo mount /dev/xvdb /data

# Make mount persist after reboot
echo '/dev/xvdb /data ext4 defaults,nofail 0 2' | sudo tee -a /etc/fstab

# Resize EBS volume (online — no downtime for gp3)
aws ec2 modify-volume --volume-id vol-0abc123 --size 200

# On instance: extend filesystem after resize
sudo growpart /dev/xvdb 1
sudo resize2fs /dev/xvdb
```

### 5.2 EBS Snapshots

```bash
# Create snapshot (point-in-time backup)
aws ec2 create-snapshot \
    --volume-id vol-0abc123 \
    --description "Daily backup $(date +%Y-%m-%d)" \
    --tag-specifications 'ResourceType=snapshot,Tags=[{Key=Name,Value=data-backup}]'

# Copy snapshot to another region
aws ec2 copy-snapshot \
    --source-region ap-south-1 \
    --source-snapshot-id snap-0abc123 \
    --destination-region eu-west-1 \
    --description "DR copy"

# Create volume from snapshot
aws ec2 create-volume \
    --snapshot-id snap-0abc123 \
    --availability-zone ap-south-1b \
    --volume-type gp3

# Automate snapshots with Data Lifecycle Manager
aws dlm create-lifecycle-policy \
    --description "Daily EBS snapshots" \
    --state ENABLED \
    --execution-role-arn arn:aws:iam::123456:role/AWSDataLifecycleManagerDefaultRole \
    --policy-details '{
        "PolicyType": "EBS_SNAPSHOT_MANAGEMENT",
        "ResourceTypes": ["VOLUME"],
        "TargetTags": [{"Key": "Backup", "Value": "true"}],
        "Schedules": [{
            "Name": "Daily",
            "CreateRule": {"Interval": 24, "IntervalUnit": "HOURS", "Times": ["03:00"]},
            "RetainRule": {"Count": 7}
        }]
    }'
```

### 5.3 Instance Store

**Instance Store** is temporary block storage physically attached to the host. It is extremely fast but data is lost when the instance stops/terminates.

```
Instance Store vs EBS:
┌─────────────────┬──────────────────┬──────────────────┐
│ Feature         │ Instance Store   │ EBS              │
├─────────────────┼──────────────────┼──────────────────┤
│ Persistence     │ ❌ Temporary     │ ✅ Persistent     │
│ Speed           │ ✅ Fastest NVMe  │ Good             │
│ Cost            │ Included in type │ Extra charge     │
│ Survive stop    │ ❌ No            │ ✅ Yes            │
│ Survive reboot  │ ✅ Yes           │ ✅ Yes            │
│ Use case        │ Cache, temp data │ OS, app, DB data │
└─────────────────┴──────────────────┴──────────────────┘
```

### 5.4 EFS (Elastic File System)

**EFS** is a managed NFS file system that can be **mounted on multiple EC2 instances simultaneously** across AZs.

```
           EC2-1 (AZ-1) ──┐
           EC2-2 (AZ-1) ──┤──► EFS (shared filesystem)
           EC2-3 (AZ-2) ──┘    auto-scales, multi-AZ

Use cases:
  • Shared content between web servers
  • Container persistent storage (ECS/EKS)
  • Home directories
  • CMS media files (WordPress uploads)
```

```bash
# Create EFS filesystem
aws efs create-file-system \
    --performance-mode generalPurpose \
    --throughput-mode bursting \
    --encrypted \
    --tags Key=Name,Value=shared-efs

# Create mount target in each subnet
aws efs create-mount-target \
    --file-system-id fs-0abc123 \
    --subnet-id subnet-0abc123 \
    --security-groups sg-EFS

# Mount on EC2 instance
sudo apt-get install -y amazon-efs-utils
sudo mkdir /shared
sudo mount -t efs fs-0abc123:/ /shared

# Add to /etc/fstab for persistence
echo 'fs-0abc123:/ /shared efs defaults,_netdev 0 0' | sudo tee -a /etc/fstab
```

---

## 6. Networking & Elastic IPs

### 6.1 Public vs Private IP

```
Public IP:
  • Assigned from AWS pool at launch (if enabled)
  • Changes every time instance is stopped/started
  • Used for internet-facing access
  • FREE while instance is running

Private IP:
  • Assigned from VPC CIDR block
  • Never changes (static within VPC)
  • Used for internal VPC communication
  • Always present

Elastic IP (EIP):
  • Static public IP that you own
  • Stays assigned even after stop/start
  • ~$0.005/hr when NOT associated (charged for waste)
  • Useful for: DNS A records, whitelisting by IP
```

### 6.2 Elastic IP

```bash
# Allocate an Elastic IP
EIP_ALLOC=$(aws ec2 allocate-address \
    --domain vpc \
    --query 'AllocationId' --output text)

# Associate with instance
aws ec2 associate-address \
    --instance-id i-0abc123 \
    --allocation-id $EIP_ALLOC

# Disassociate (detach from instance)
aws ec2 disassociate-address --association-id eipassoc-0abc123

# Release (delete) Elastic IP
aws ec2 release-address --allocation-id $EIP_ALLOC
```

### 6.3 Elastic Network Interfaces (ENI)

An **ENI** is a virtual network card. You can attach multiple ENIs to an instance.

```bash
# Create ENI
aws ec2 create-network-interface \
    --subnet-id subnet-0abc123 \
    --groups sg-0abc123 \
    --description "Secondary network interface"

# Attach to instance
aws ec2 attach-network-interface \
    --network-interface-id eni-0abc123 \
    --instance-id i-0abc123 \
    --device-index 1

# Move ENI to another instance (for failover)
aws ec2 detach-network-interface --attachment-id eni-attach-0abc123
aws ec2 attach-network-interface --network-interface-id eni-0abc123 \
    --instance-id i-NEW123 --device-index 1
```

### 6.4 Placement Groups

Control the **physical placement** of your instances:

```
Cluster Placement Group:
  • All instances in same rack/AZ
  • Ultra-low latency, 10 Gbps bandwidth
  • Use case: HPC, big data, ML training
  • Risk: single point of hardware failure

Spread Placement Group:
  • Each instance on different hardware
  • Max 7 instances per AZ
  • Use case: critical apps needing HA

Partition Placement Group:
  • Groups of instances on separate partitions (racks)
  • Up to 7 partitions per AZ, hundreds of instances
  • Use case: Hadoop, Kafka, Cassandra
```

```bash
# Create placement group
aws ec2 create-placement-group \
    --group-name my-cluster-pg \
    --strategy cluster

# Launch instance into placement group
aws ec2 run-instances \
    --image-id ami-0abc123 \
    --instance-type c5n.xlarge \
    --placement '{"GroupName": "my-cluster-pg"}'
```

---

## 7. Security Groups & Key Pairs

### 7.1 Security Groups

Security Groups are **stateful virtual firewalls** at the instance level.

```bash
# Create security group
SG_ID=$(aws ec2 create-security-group \
    --group-name web-server-sg \
    --description "Web server security group" \
    --vpc-id vpc-0abc123 \
    --query 'GroupId' --output text)

# Allow HTTP
aws ec2 authorize-security-group-ingress \
    --group-id $SG_ID --protocol tcp --port 80 --cidr 0.0.0.0/0

# Allow HTTPS
aws ec2 authorize-security-group-ingress \
    --group-id $SG_ID --protocol tcp --port 443 --cidr 0.0.0.0/0

# Allow SSH from your IP only
aws ec2 authorize-security-group-ingress \
    --group-id $SG_ID --protocol tcp --port 22 --cidr $(curl -s ifconfig.me)/32

# Allow all traffic from another SG (e.g., ALB to EC2)
aws ec2 authorize-security-group-ingress \
    --group-id $APP_SG --protocol tcp --port 8080 \
    --source-group $ALB_SG

# List rules
aws ec2 describe-security-groups --group-ids $SG_ID

# Remove a rule
aws ec2 revoke-security-group-ingress \
    --group-id $SG_ID --protocol tcp --port 22 --cidr 0.0.0.0/0
```

### 7.2 Key Pairs

```bash
# Create key pair and save locally
aws ec2 create-key-pair \
    --key-name my-prod-key \
    --key-type ed25519 \
    --query 'KeyMaterial' \
    --output text > my-prod-key.pem

chmod 400 my-prod-key.pem

# Import existing public key
aws ec2 import-key-pair \
    --key-name my-imported-key \
    --public-key-material fileb://~/.ssh/id_rsa.pub

# List key pairs
aws ec2 describe-key-pairs --query 'KeyPairs[*].[KeyName,KeyFingerprint]' --output table

# Delete key pair
aws ec2 delete-key-pair --key-name my-old-key
```

### 7.3 IAM Roles for EC2

Never store AWS credentials on EC2. Use **IAM Roles** — credentials are auto-rotated and available via the Instance Metadata Service.

```bash
# Create IAM role for EC2
aws iam create-role \
    --role-name EC2-App-Role \
    --assume-role-policy-document '{
        "Version": "2012-10-17",
        "Statement": [{
            "Effect": "Allow",
            "Principal": {"Service": "ec2.amazonaws.com"},
            "Action": "sts:AssumeRole"
        }]
    }'

# Attach policies
aws iam attach-role-policy \
    --role-name EC2-App-Role \
    --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

aws iam attach-role-policy \
    --role-name EC2-App-Role \
    --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore

# Create instance profile and attach role
aws iam create-instance-profile --instance-profile-name EC2-App-Profile
aws iam add-role-to-instance-profile \
    --instance-profile-name EC2-App-Profile \
    --role-name EC2-App-Role

# Attach profile when launching
aws ec2 run-instances \
    --image-id ami-0abc123 \
    --instance-type t3.micro \
    --iam-instance-profile Name=EC2-App-Profile \
    ...

# Attach/replace role on running instance
aws ec2 associate-iam-instance-profile \
    --instance-id i-0abc123 \
    --iam-instance-profile Name=EC2-App-Profile
```

```python
# On the EC2 instance — SDK automatically uses the role
import boto3

# No credentials needed — role provides them automatically
s3 = boto3.client('s3')
response = s3.list_buckets()
print([b['Name'] for b in response['Buckets']])
```

---

## 8. AMIs — Amazon Machine Images

### 8.1 What is an AMI?

An **AMI** is a template that contains the software configuration (OS, application server, applications) required to launch an EC2 instance.

```
AMI contents:
├── Root volume snapshot (OS + software)
├── Launch permissions (who can use it)
├── Block device mappings (which volumes to attach)
└── Architecture (x86_64 or arm64)

AMI types:
  • AWS provided   → Amazon Linux 2023, Ubuntu, Windows
  • AWS Marketplace → Commercial software (SAP, Fortinet)
  • Community AMIs  → Shared by others (use with caution)
  • Your own AMIs   → Custom golden images
```

### 8.2 Creating a Custom AMI (Golden Image)

```bash
# Launch base instance and configure it
# Then create AMI from it

# Create AMI (instance will briefly stop if not using --no-reboot)
AMI_ID=$(aws ec2 create-image \
    --instance-id i-0abc123 \
    --name "my-app-ami-$(date +%Y%m%d)" \
    --description "App server with Node.js 20 and Nginx" \
    --no-reboot \
    --tag-specifications 'ResourceType=image,Tags=[{Key=Name,Value=app-golden-image}]' \
    --query 'ImageId' --output text)

echo "Creating AMI: $AMI_ID"

# Wait until available
aws ec2 wait image-available --image-ids $AMI_ID

# Launch new instance from your AMI
aws ec2 run-instances \
    --image-id $AMI_ID \
    --instance-type t3.medium \
    --key-name my-prod-key \
    --security-group-ids sg-0abc123

# Share AMI with another AWS account
aws ec2 modify-image-attribute \
    --image-id $AMI_ID \
    --launch-permission '{"Add": [{"UserId": "234567890123"}]}'

# Copy AMI to another region
aws ec2 copy-image \
    --source-image-id $AMI_ID \
    --source-region ap-south-1 \
    --region us-east-1 \
    --name "my-app-ami-us-copy"

# Deregister (delete) AMI
aws ec2 deregister-image --image-id $AMI_ID
```

### 8.3 EC2 Image Builder

Automate AMI creation with a pipeline:

```bash
# Create an Image Builder pipeline via CloudFormation/CDK
# Or use the console: EC2 → AMI Catalog → Image Builder

aws imagebuilder create-image-pipeline \
    --name my-app-pipeline \
    --image-recipe-arn arn:aws:imagebuilder:ap-south-1:123456:image-recipe/my-recipe/1.0.0 \
    --infrastructure-configuration-arn arn:aws:imagebuilder:...:infrastructure-configuration/my-infra \
    --distribution-configuration-arn arn:aws:imagebuilder:...:distribution-configuration/my-dist \
    --schedule '{"ScheduleExpression": "cron(0 2 * * MON)", "PipelineExecutionStartCondition": "EXPRESSION_MATCH_ONLY"}'
```

---

## 9. Auto Scaling & Load Balancing

### 9.1 Auto Scaling Overview

**Auto Scaling** automatically adjusts the number of EC2 instances based on demand.

```
Low traffic  → Scale In  → 2 instances
High traffic → Scale Out → 10 instances

Components:
  Launch Template   → "what to launch" (AMI, type, SG, key)
  Auto Scaling Group → "how many and where to launch"
  Scaling Policies  → "when to scale"
```

### 9.2 Launch Template

```bash
# Create Launch Template
aws ec2 create-launch-template \
    --launch-template-name app-server-lt \
    --version-description "v1 - initial" \
    --launch-template-data '{
        "ImageId": "ami-0f58b397bc5c1f2e8",
        "InstanceType": "t3.medium",
        "KeyName": "my-prod-key",
        "SecurityGroupIds": ["sg-APP_SG_ID"],
        "IamInstanceProfile": {"Name": "EC2-App-Profile"},
        "UserData": "'"$(base64 -w0 user-data.sh)"'",
        "BlockDeviceMappings": [{
            "DeviceName": "/dev/xvda",
            "Ebs": {
                "VolumeSize": 30,
                "VolumeType": "gp3",
                "Encrypted": true,
                "DeleteOnTermination": true
            }
        }],
        "TagSpecifications": [{
            "ResourceType": "instance",
            "Tags": [{"Key": "Name", "Value": "app-server"}, {"Key": "Env", "Value": "prod"}]
        }],
        "MetadataOptions": {
            "HttpTokens": "required",
            "HttpEndpoint": "enabled"
        }
    }'
```

### 9.3 Auto Scaling Group

```bash
# Create Auto Scaling Group
aws autoscaling create-auto-scaling-group \
    --auto-scaling-group-name app-asg \
    --launch-template LaunchTemplateName=app-server-lt,Version='$Latest' \
    --min-size 2 \
    --max-size 10 \
    --desired-capacity 2 \
    --vpc-zone-identifier "subnet-APP_AZ1,subnet-APP_AZ2" \
    --target-group-arns arn:aws:elasticloadbalancing:ap-south-1:123456:targetgroup/app-tg/abc123 \
    --health-check-type ELB \
    --health-check-grace-period 300 \
    --tags Key=Name,Value=app-asg-instance,PropagateAtLaunch=true

# Target Tracking Policy — keep CPU at 60%
aws autoscaling put-scaling-policy \
    --auto-scaling-group-name app-asg \
    --policy-name cpu-target-tracking \
    --policy-type TargetTrackingScaling \
    --target-tracking-configuration '{
        "PredefinedMetricSpecification": {
            "PredefinedMetricType": "ASGAverageCPUUtilization"
        },
        "TargetValue": 60.0,
        "ScaleInCooldown": 300,
        "ScaleOutCooldown": 60
    }'

# Scheduled Scaling — scale up at 8am, down at 8pm
aws autoscaling put-scheduled-action \
    --auto-scaling-group-name app-asg \
    --scheduled-action-name scale-up-morning \
    --cron "0 8 * * MON-FRI" \
    --desired-capacity 5

aws autoscaling put-scheduled-action \
    --auto-scaling-group-name app-asg \
    --scheduled-action-name scale-down-night \
    --cron "0 20 * * MON-FRI" \
    --desired-capacity 2
```

### 9.4 Application Load Balancer (ALB)

```bash
# Create ALB
ALB_ARN=$(aws elbv2 create-load-balancer \
    --name app-alb \
    --subnets subnet-PUBLIC_AZ1 subnet-PUBLIC_AZ2 \
    --security-groups sg-ALB_SG \
    --scheme internet-facing \
    --type application \
    --query 'LoadBalancers[0].LoadBalancerArn' --output text)

# Create Target Group
TG_ARN=$(aws elbv2 create-target-group \
    --name app-tg \
    --protocol HTTP \
    --port 8080 \
    --vpc-id vpc-0abc123 \
    --health-check-path /health \
    --health-check-interval-seconds 30 \
    --healthy-threshold-count 2 \
    --unhealthy-threshold-count 3 \
    --target-type instance \
    --query 'TargetGroups[0].TargetGroupArn' --output text)

# Create HTTP listener (redirect to HTTPS)
aws elbv2 create-listener \
    --load-balancer-arn $ALB_ARN \
    --protocol HTTP --port 80 \
    --default-actions '[{
        "Type": "redirect",
        "RedirectConfig": {
            "Protocol": "HTTPS", "Port": "443",
            "StatusCode": "HTTP_301"
        }
    }]'

# Create HTTPS listener
aws elbv2 create-listener \
    --load-balancer-arn $ALB_ARN \
    --protocol HTTPS --port 443 \
    --certificates CertificateArn=arn:aws:acm:...:certificate/abc123 \
    --default-actions '[{
        "Type": "forward",
        "TargetGroupArn": "'"$TG_ARN"'"
    }]'
```

---

## 10. Advanced Features

### 10.1 Spot Instances

**Spot Instances** use spare AWS capacity at up to **90% discount**. AWS can reclaim them with a 2-minute warning.

```
On-Demand price:  $0.10/hr
Spot price:       $0.01/hr  (90% savings!)

Best for: batch jobs, CI/CD, ML training, stateless workers
Avoid for: databases, stateful apps, long-running tasks
```

```bash
# Request a Spot Instance
aws ec2 request-spot-instances \
    --spot-price "0.05" \
    --instance-count 1 \
    --type one-time \
    --launch-specification '{
        "ImageId": "ami-0abc123",
        "InstanceType": "c5.xlarge",
        "KeyName": "my-key",
        "SecurityGroupIds": ["sg-0abc123"],
        "SubnetId": "subnet-0abc123"
    }'

# Better: use Spot within Auto Scaling Group with mixed instances
aws autoscaling create-auto-scaling-group \
    --auto-scaling-group-name mixed-asg \
    --mixed-instances-policy '{
        "LaunchTemplate": {
            "LaunchTemplateSpecification": {
                "LaunchTemplateName": "app-server-lt",
                "Version": "$Latest"
            },
            "Overrides": [
                {"InstanceType": "t3.medium"},
                {"InstanceType": "t3a.medium"},
                {"InstanceType": "t2.medium"}
            ]
        },
        "InstancesDistribution": {
            "OnDemandPercentageAboveBaseCapacity": 20,
            "SpotAllocationStrategy": "capacity-optimized"
        }
    }' \
    --min-size 2 --max-size 20 --desired-capacity 4 \
    --vpc-zone-identifier "subnet-AZ1,subnet-AZ2"
```

### 10.2 Reserved Instances & Savings Plans

```
Pricing options:
┌────────────────────┬───────────┬──────────────────────────────────┐
│ Option             │ Discount  │ Commitment                        │
├────────────────────┼───────────┼──────────────────────────────────┤
│ On-Demand          │ 0%        │ None — pay per hour               │
│ Savings Plans      │ ~40-66%   │ $/hr commitment for 1 or 3 years  │
│ Reserved Instances │ ~40-60%   │ Specific instance type, 1-3 years │
│ Spot               │ ~60-90%   │ None — but can be interrupted     │
└────────────────────┴───────────┴──────────────────────────────────┘
```

### 10.3 Instance Metadata Service (IMDS)

Access instance metadata from within the instance:

```bash
# IMDSv2 (recommended — token-based, secure)
TOKEN=$(curl -X PUT "http://169.254.169.254/latest/api/token" \
    -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")

# Get instance metadata
curl -H "X-aws-ec2-metadata-token: $TOKEN" \
    http://169.254.169.254/latest/meta-data/instance-id

curl -H "X-aws-ec2-metadata-token: $TOKEN" \
    http://169.254.169.254/latest/meta-data/instance-type

curl -H "X-aws-ec2-metadata-token: $TOKEN" \
    http://169.254.169.254/latest/meta-data/placement/availability-zone

# Get IAM role credentials
curl -H "X-aws-ec2-metadata-token: $TOKEN" \
    http://169.254.169.254/latest/meta-data/iam/security-credentials/EC2-App-Role
```

```python
# In Python — get metadata programmatically
import requests

TOKEN = requests.put(
    'http://169.254.169.254/latest/api/token',
    headers={'X-aws-ec2-metadata-token-ttl-seconds': '21600'}
).text

def get_metadata(path):
    return requests.get(
        f'http://169.254.169.254/latest/meta-data/{path}',
        headers={'X-aws-ec2-metadata-token': TOKEN}
    ).text

instance_id = get_metadata('instance-id')
az           = get_metadata('placement/availability-zone')
instance_type = get_metadata('instance-type')
print(f"{instance_id} | {instance_type} | {az}")
```

### 10.4 AWS Systems Manager (SSM)

SSM lets you manage EC2 instances **without SSH** — no open port 22 needed.

```bash
# Run commands on instances without SSH
aws ssm send-command \
    --instance-ids i-0abc123 \
    --document-name AWS-RunShellScript \
    --parameters '{"commands": ["df -h", "free -m", "uptime"]}' \
    --query 'Command.CommandId' --output text

# Get command output
aws ssm get-command-invocation \
    --command-id CMD_ID \
    --instance-id i-0abc123 \
    --query 'StandardOutputContent'

# Start interactive session (like SSH but via SSM)
aws ssm start-session --target i-0abc123

# Patch all instances
aws ssm create-patch-baseline \
    --name prod-patch-baseline \
    --operating-system UBUNTU \
    --approval-rules '{"PatchRules": [{"PatchFilterGroup": {"PatchFilters": [{"Key": "PRIORITY", "Values": ["Required", "Important"]}]}, "ApproveAfterDays": 7}]}'
```

### 10.5 EC2 Hibernate

Hibernate saves instance RAM to EBS, so the instance resumes exactly where it left off — faster than a full restart.

```bash
# Launch instance with hibernation enabled
aws ec2 run-instances \
    --image-id ami-0abc123 \
    --instance-type t3.medium \
    --hibernation-options Configured=true \
    --block-device-mappings '[{
        "DeviceName": "/dev/xvda",
        "Ebs": {"Encrypted": true, "VolumeSize": 30}
    }]'

# Hibernate instance
aws ec2 stop-instances \
    --instance-ids i-0abc123 \
    --hibernate
```

---

## 11. Real-World Example — Full Production Setup

### 🏗️ Project: Highly Available Node.js Web Application

**Architecture:**
```
            Internet
                │
    ┌───────────▼───────────┐
    │  Application Load     │
    │  Balancer (ALB)       │  ← public subnets AZ1 + AZ2
    └───────────┬───────────┘
                │
    ┌───────────▼───────────┐
    │  Auto Scaling Group   │  ← private app subnets AZ1 + AZ2
    │  (min 2, max 10)      │
    │  EC2: t3.medium       │
    │  Node.js + PM2        │
    └───────────┬───────────┘
                │
    ┌───────────▼───────────┐
    │  RDS Aurora +         │  ← private DB subnets
    │  ElastiCache Redis    │
    └───────────────────────┘
```

### Complete Terraform Setup

```hcl
# ec2.tf — Production EC2 Auto Scaling with Terraform

# ── LAUNCH TEMPLATE ────────────────────────────────────────
resource "aws_launch_template" "app" {
  name_prefix   = "app-server-"
  image_id      = data.aws_ami.ubuntu.id
  instance_type = "t3.medium"
  key_name      = var.key_pair_name

  vpc_security_group_ids = [var.app_sg_id]

  iam_instance_profile {
    name = aws_iam_instance_profile.app.name
  }

  block_device_mappings {
    device_name = "/dev/xvda"
    ebs {
      volume_size           = 30
      volume_type           = "gp3"
      encrypted             = true
      delete_on_termination = true
    }
  }

  metadata_options {
    http_endpoint               = "enabled"
    http_tokens                 = "required"   # IMDSv2 only
    http_put_response_hop_limit = 1
  }

  monitoring { enabled = true }

  user_data = base64encode(templatefile("user-data.sh", {
    app_version  = var.app_version
    db_endpoint  = var.db_endpoint
    redis_endpoint = var.redis_endpoint
    s3_bucket    = var.assets_bucket
  }))

  tag_specifications {
    resource_type = "instance"
    tags = {
      Name = "app-server"
      Env  = "production"
    }
  }

  lifecycle { create_before_destroy = true }
}

# ── AUTO SCALING GROUP ─────────────────────────────────────
resource "aws_autoscaling_group" "app" {
  name                = "app-asg"
  min_size            = 2
  max_size            = 10
  desired_capacity    = 2
  vpc_zone_identifier = var.app_subnet_ids
  target_group_arns   = [aws_lb_target_group.app.arn]
  health_check_type   = "ELB"
  health_check_grace_period = 300

  launch_template {
    id      = aws_launch_template.app.id
    version = "$Latest"
  }

  instance_refresh {
    strategy = "Rolling"
    preferences {
      min_healthy_percentage = 50
    }
  }

  tag {
    key                 = "Name"
    value               = "app-asg-instance"
    propagate_at_launch = true
  }
}

# ── TARGET TRACKING SCALING ────────────────────────────────
resource "aws_autoscaling_policy" "cpu" {
  name                   = "cpu-target-tracking"
  autoscaling_group_name = aws_autoscaling_group.app.name
  policy_type            = "TargetTrackingScaling"

  target_tracking_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ASGAverageCPUUtilization"
    }
    target_value       = 60.0
    scale_in_cooldown  = 300
    scale_out_cooldown = 60
  }
}

# ── APPLICATION LOAD BALANCER ──────────────────────────────
resource "aws_lb" "app" {
  name               = "app-alb"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [var.alb_sg_id]
  subnets            = var.public_subnet_ids

  enable_deletion_protection = true
  drop_invalid_header_fields = true

  access_logs {
    bucket  = var.logs_bucket
    prefix  = "alb"
    enabled = true
  }

  tags = { Name = "app-alb", Env = "production" }
}

resource "aws_lb_target_group" "app" {
  name     = "app-tg"
  port     = 8080
  protocol = "HTTP"
  vpc_id   = var.vpc_id

  health_check {
    path                = "/health"
    interval            = 30
    timeout             = 5
    healthy_threshold   = 2
    unhealthy_threshold = 3
    matcher             = "200"
  }
}

resource "aws_lb_listener" "https" {
  load_balancer_arn = aws_lb.app.arn
  port              = 443
  protocol          = "HTTPS"
  certificate_arn   = var.acm_certificate_arn
  ssl_policy        = "ELBSecurityPolicy-TLS13-1-2-2021-06"

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.app.arn
  }
}

resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.app.arn
  port              = 80
  protocol          = "HTTP"

  default_action {
    type = "redirect"
    redirect {
      port        = "443"
      protocol    = "HTTPS"
      status_code = "HTTP_301"
    }
  }
}

# ── LATEST UBUNTU AMI ──────────────────────────────────────
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]   # Canonical

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }
}

# ── IAM ROLE FOR EC2 ───────────────────────────────────────
resource "aws_iam_role" "app" {
  name = "EC2-App-Role"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy_attachment" "ssm" {
  role       = aws_iam_role.app.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
}

resource "aws_iam_role_policy_attachment" "cloudwatch" {
  role       = aws_iam_role.app.name
  policy_arn = "arn:aws:iam::aws:policy/CloudWatchAgentServerPolicy"
}

resource "aws_iam_instance_profile" "app" {
  name = "EC2-App-Profile"
  role = aws_iam_role.app.name
}

output "alb_dns_name" { value = aws_lb.app.dns_name }
```

### User Data Script

```bash
#!/bin/bash
# user-data.sh — Production bootstrap

set -e
exec > >(tee /var/log/user-data.log) 2>&1
echo "=== Bootstrap started: $(date) ==="

# Update system
apt-get update -y && apt-get upgrade -y

# Install Node.js 20
curl -fsSL https://deb.nodesource.com/setup_20.x | bash -
apt-get install -y nodejs

# Install PM2 (process manager)
npm install -g pm2

# Install CloudWatch agent
wget -q https://s3.amazonaws.com/amazoncloudwatch-agent/ubuntu/amd64/latest/amazon-cloudwatch-agent.deb
dpkg -i amazon-cloudwatch-agent.deb

# Fetch app from S3
aws s3 cp s3://${s3_bucket}/app/app-${app_version}.tar.gz /opt/app.tar.gz
mkdir -p /opt/app
tar -xzf /opt/app.tar.gz -C /opt/app

# Set environment variables
cat > /opt/app/.env << EOF
NODE_ENV=production
PORT=8080
DB_HOST=${db_endpoint}
REDIS_HOST=${redis_endpoint}
EOF

# Install dependencies and start
cd /opt/app
npm ci --production
pm2 start ecosystem.config.js --env production
pm2 startup systemd -u ubuntu --hp /home/ubuntu
pm2 save

# Configure CloudWatch agent
cat > /opt/aws/amazon-cloudwatch-agent/etc/config.json << 'EOF'
{
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [
          {
            "file_path": "/opt/app/logs/app.log",
            "log_group_name": "/app/application",
            "log_stream_name": "{instance_id}"
          }
        ]
      }
    }
  },
  "metrics": {
    "append_dimensions": {"InstanceId": "${aws:InstanceId}"},
    "metrics_collected": {
      "mem": {"measurement": ["mem_used_percent"]},
      "disk": {"measurement": ["used_percent"], "resources": ["/"]}
    }
  }
}
EOF
/opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
    -a fetch-config -m ec2 -c file:/opt/aws/amazon-cloudwatch-agent/etc/config.json -s

echo "=== Bootstrap complete: $(date) ==="
```

---

## 12. Best Practices

### ✅ Security
- **Never use root account** — use IAM users and roles
- **Use IAM Roles** for EC2 — never store credentials on instances
- **Enforce IMDSv2** — prevent SSRF attacks on metadata endpoint
- **No SSH port 22 open to 0.0.0.0/0** — use SSM Session Manager
- **Encrypt all EBS volumes** — set account-level encryption default
- **Use Security Groups with least privilege** — only required ports
- **Enable VPC Flow Logs** — for network auditing

### ✅ Availability
- **Spread across multiple AZs** — minimum 2 AZs for production
- **Use Auto Scaling Groups** — never run bare EC2 in production
- **Use ALB health checks** — replace unhealthy instances automatically
- **Test your failover** — regularly simulate AZ failures

### ✅ Performance
- **Use Graviton (t4g, m6g, c6g)** instances — 40% cheaper, often faster
- **Right-size instances** — use CloudWatch metrics to find over/under-provisioned
- **Use EBS gp3** — better than gp2, same or lower cost
- **Enable Enhanced Networking** — ENA for up to 100 Gbps

### ✅ Cost Optimization
- **Use Savings Plans** for baseline steady-state workloads (1–3 yr)
- **Use Spot Instances** for fault-tolerant batch/stateless workloads
- **Stop dev instances overnight** — use Lambda + EventBridge scheduler
- **Delete unused EBS volumes, snapshots, and EIPs**
- **Use Auto Scaling** — don't run max capacity 24/7
- **AWS Compute Optimizer** — get right-sizing recommendations

### ✅ Operations
- **Use Launch Templates** (not Launch Configurations — deprecated)
- **Build golden AMIs** — faster launch, consistent environments
- **Tag everything** — Name, Env, Team, CostCenter, Application
- **Use SSM Parameter Store** for config, Secrets Manager for secrets
- **Enable termination protection** on critical instances
- **Monitor with CloudWatch** — CPU, memory (needs agent), disk

---

## 13. Pricing Summary

> *Approximate prices for ap-south-1 (Mumbai). Varies by region.*

| Instance | vCPU | RAM | On-Demand/hr | Spot (approx) |
|---|---|---|---|---|
| t3.micro | 2 | 1 GB | $0.0116 | ~$0.004 |
| t3.medium | 2 | 4 GB | $0.0464 | ~$0.015 |
| t3.large | 2 | 8 GB | $0.0928 | ~$0.030 |
| m5.large | 2 | 8 GB | $0.111 | ~$0.035 |
| m5.xlarge | 4 | 16 GB | $0.222 | ~$0.070 |
| c5.xlarge | 4 | 8 GB | $0.194 | ~$0.060 |
| r5.large | 2 | 16 GB | $0.148 | ~$0.045 |
| p3.2xlarge | 8 | 61 GB | $3.823 | ~$1.20 |

**Additional costs:**
- EBS gp3: ~$0.096/GB-month
- Data transfer OUT: $0.09/GB (first 10 TB)
- EIP not attached: $0.005/hr
- ALB: $0.016/hr + $0.008/LCU-hr

**💡 Key savings strategies:**
- Graviton (t4g vs t3): ~20% cheaper
- Savings Plans (1 yr, no upfront): ~40% off On-Demand
- Spot Instances: up to 90% off On-Demand
- Stop unused dev instances: 100% savings when not running

---

## 14. Quick Reference Cheat Sheet

```bash
# ── LAUNCH & MANAGE ───────────────────────────────────────
aws ec2 run-instances --image-id ami-xxx --instance-type t3.micro --key-name mykey ...
aws ec2 describe-instances --filters Name=instance-state-name,Values=running
aws ec2 stop-instances    --instance-ids i-xxx
aws ec2 start-instances   --instance-ids i-xxx
aws ec2 reboot-instances  --instance-ids i-xxx
aws ec2 terminate-instances --instance-ids i-xxx
aws ec2 modify-instance-attribute --instance-id i-xxx --instance-type '{"Value":"m5.large"}'

# ── AMIs ──────────────────────────────────────────────────
aws ec2 create-image --instance-id i-xxx --name "my-ami" --no-reboot
aws ec2 describe-images --owners self
aws ec2 deregister-image --image-id ami-xxx
aws ec2 copy-image --source-image-id ami-xxx --source-region us-east-1 --region ap-south-1 --name copy

# ── EBS ───────────────────────────────────────────────────
aws ec2 create-volume --size 100 --volume-type gp3 --availability-zone ap-south-1a
aws ec2 attach-volume --volume-id vol-xxx --instance-id i-xxx --device /dev/xvdb
aws ec2 detach-volume --volume-id vol-xxx
aws ec2 delete-volume --volume-id vol-xxx
aws ec2 create-snapshot --volume-id vol-xxx --description "backup"
aws ec2 modify-volume --volume-id vol-xxx --size 200   # online resize

# ── SECURITY GROUPS ───────────────────────────────────────
aws ec2 create-security-group --group-name my-sg --description "desc" --vpc-id vpc-xxx
aws ec2 authorize-security-group-ingress --group-id sg-xxx --protocol tcp --port 80 --cidr 0.0.0.0/0
aws ec2 revoke-security-group-ingress    --group-id sg-xxx --protocol tcp --port 80 --cidr 0.0.0.0/0
aws ec2 describe-security-groups --group-ids sg-xxx

# ── ELASTIC IPs ───────────────────────────────────────────
aws ec2 allocate-address --domain vpc
aws ec2 associate-address --instance-id i-xxx --allocation-id eipalloc-xxx
aws ec2 disassociate-address --association-id eipassoc-xxx
aws ec2 release-address --allocation-id eipalloc-xxx

# ── KEY PAIRS ─────────────────────────────────────────────
aws ec2 create-key-pair --key-name mykey --query 'KeyMaterial' --output text > mykey.pem
aws ec2 describe-key-pairs
aws ec2 delete-key-pair --key-name mykey

# ── AUTO SCALING ──────────────────────────────────────────
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names app-asg
aws autoscaling set-desired-capacity --auto-scaling-group-name app-asg --desired-capacity 5
aws autoscaling update-auto-scaling-group --auto-scaling-group-name app-asg --max-size 20
aws autoscaling terminate-instance-in-auto-scaling-group --instance-id i-xxx --no-should-decrement-desired-capacity

# ── SSM ───────────────────────────────────────────────────
aws ssm start-session --target i-xxx
aws ssm send-command --instance-ids i-xxx --document-name AWS-RunShellScript --parameters commands=["uptime"]
aws ssm describe-instance-information   # list managed instances

# ── USEFUL FILTERS ────────────────────────────────────────
# All running instances with name
aws ec2 describe-instances \
    --filters Name=instance-state-name,Values=running \
    --query 'Reservations[*].Instances[*].[InstanceId,InstanceType,PublicIpAddress,Tags[?Key==`Name`].Value|[0]]' \
    --output table

# Find instances by tag
aws ec2 describe-instances \
    --filters "Name=tag:Env,Values=production" \
    --query 'Reservations[*].Instances[*].InstanceId' \
    --output text
```

---

## Summary

```
EC2 Learning Path:
┌──────────────────────────────────────────────────────────────────────┐
│  BASICS         → Launch, connect, user data, Boto3                  │
│  INSTANCE TYPES → t/m/c/r/p families, Graviton, right-sizing         │
│  STORAGE        → EBS types, snapshots, Instance Store, EFS          │
│  NETWORKING     → Elastic IPs, ENIs, Placement Groups                │
│  SECURITY       → Security Groups, Key Pairs, IAM Roles, IMDSv2      │
│  AMIs           → Custom images, Image Builder, golden AMI pattern   │
│  SCALING        → Launch Templates, ASG, ALB, target tracking        │
│  ADVANCED       → Spot Instances, Savings Plans, SSM, Hibernate      │
│  PRODUCTION     → Full HA app: ALB + ASG + Terraform + user data     │
└──────────────────────────────────────────────────────────────────────┘
```

> **Next Steps:** Explore **AWS ECS/EKS** (run containers on EC2), **AWS Lambda** (serverless — no EC2 management), and **AWS CloudFormation/CDK** (infrastructure as code for EC2 stacks).

---

*Document created for learning purposes. Always refer to the [official AWS EC2 documentation](https://docs.aws.amazon.com/ec2/) for the latest information.*
