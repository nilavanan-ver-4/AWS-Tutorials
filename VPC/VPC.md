# 🌐 AWS VPC — Complete Learning Guide
### From Overview to Advanced with Real Examples

---

## 📌 Table of Contents

1. [Overview](#1-overview)
2. [Core Concepts](#2-core-concepts)
3. [Getting Started — Basics](#3-getting-started--basics)
4. [Subnets — Public & Private](#4-subnets--public--private)
5. [Route Tables](#5-route-tables)
6. [Internet Gateway & NAT Gateway](#6-internet-gateway--nat-gateway)
7. [Security Groups & NACLs](#7-security-groups--nacls)
8. [VPC Peering](#8-vpc-peering)
9. [Advanced Features](#9-advanced-features)
10. [Real-World Example — Full 3-Tier Architecture](#10-real-world-example--full-3-tier-architecture)
11. [Best Practices](#11-best-practices)
12. [Quick Reference Cheat Sheet](#12-quick-reference-cheat-sheet)

---

## 1. Overview

### What is AWS VPC?

**Amazon Virtual Private Cloud (VPC)** is your own **isolated, private network** inside AWS. It lets you define and control the networking environment in which your AWS resources (EC2, RDS, Lambda, etc.) operate.

Think of a VPC as **your own data center inside AWS** — you control:
- The IP address range
- Subnets (network segments)
- Route tables (traffic routing)
- Firewalls (Security Groups & NACLs)
- Gateways (Internet, NAT, VPN)

### Why VPC?

Without VPC, all your resources would be on a shared public network — a massive security risk. VPC gives you:

```
✅ Network isolation      — your resources are invisible to others
✅ Traffic control        — decide what goes in and out
✅ Security layers        — multiple firewall mechanisms
✅ Hybrid connectivity    — connect to your on-premise data center
✅ Custom IP ranges       — define your own CIDR blocks
```

### VPC Key Facts

| Property | Value |
|---|---|
| Default VPCs per region | 5 (soft limit) |
| Subnets per VPC | 200 |
| IPv4 CIDR block size | /16 (65,536 IPs) to /28 (16 IPs) |
| Availability Zones | spans all AZs in a region |
| Cost | VPC itself is **free** (pay for NAT GW, VPN, etc.) |

---

## 2. Core Concepts

### 2.1 CIDR Blocks (IP Ranges)

CIDR (Classless Inter-Domain Routing) notation defines IP ranges.

```
10.0.0.0/16  →  10.0.0.0  to  10.0.255.255  =  65,536 IPs
10.0.0.0/24  →  10.0.0.0  to  10.0.0.255   =  256 IPs
10.0.0.0/28  →  10.0.0.0  to  10.0.0.15    =  16 IPs

Formula: 2^(32 - prefix) = number of IPs
/16 → 2^16 = 65,536 IPs
/24 → 2^8  = 256 IPs
/28 → 2^4  = 16 IPs
```

**Private IP ranges (RFC 1918) — use these for VPCs:**
```
10.0.0.0/8        →  10.x.x.x
172.16.0.0/12     →  172.16.x.x to 172.31.x.x
192.168.0.0/16    →  192.168.x.x
```

### 2.2 VPC Architecture at a Glance

```
┌─────────────────────────────────────────────────────────────────┐
│  AWS Region (e.g., ap-south-1)                                  │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  VPC  10.0.0.0/16                                        │  │
│  │                                                           │  │
│  │  ┌─────────────────┐      ┌─────────────────┐            │  │
│  │  │  AZ-1 (ap-south-1a)   │  AZ-2 (ap-south-1b)         │  │
│  │  │                 │      │                 │            │  │
│  │  │ ┌─────────────┐ │      │ ┌─────────────┐ │            │  │
│  │  │ │Public Subnet│ │      │ │Public Subnet│ │            │  │
│  │  │ │ 10.0.1.0/24 │ │      │ │ 10.0.2.0/24 │ │            │  │
│  │  │ └─────────────┘ │      │ └─────────────┘ │            │  │
│  │  │ ┌─────────────┐ │      │ ┌─────────────┐ │            │  │
│  │  │ │Private Subnet│ │     │ │Private Subnet│ │            │  │
│  │  │ │ 10.0.3.0/24 │ │      │ │ 10.0.4.0/24 │ │            │  │
│  │  │ └─────────────┘ │      │ └─────────────┘ │            │  │
│  │  └─────────────────┘      └─────────────────┘            │  │
│  └───────────────────────────────────────────────────────────┘  │
│                           │                                     │
│                   Internet Gateway                              │
└───────────────────────────┼─────────────────────────────────────┘
                            │
                         Internet
```

### 2.3 Key Components Summary

| Component | Role |
|---|---|
| **VPC** | The isolated virtual network |
| **Subnet** | Sub-division of VPC within one AZ |
| **Route Table** | Rules for routing network traffic |
| **Internet Gateway (IGW)** | Connects VPC to the internet |
| **NAT Gateway** | Lets private subnets reach internet (one-way) |
| **Security Group** | Instance-level stateful firewall |
| **NACL** | Subnet-level stateless firewall |
| **VPC Peering** | Connect two VPCs privately |
| **VPN Gateway** | Connect VPC to on-premises network |
| **VPC Endpoint** | Private access to AWS services |

---

## 3. Getting Started — Basics

### 3.1 Default VPC

AWS creates a **default VPC** in every region automatically:
- CIDR: `172.31.0.0/16`
- One public subnet per AZ
- Internet Gateway attached
- Good for quick testing, **not for production**

### 3.2 Creating a VPC (AWS Console)

1. Go to **VPC → Your VPCs → Create VPC**
2. Choose **VPC only** or **VPC and more** (wizard)
3. Set name: `my-prod-vpc`
4. IPv4 CIDR: `10.0.0.0/16`
5. Leave IPv6 as "No"
6. Tenancy: Default
7. Click **Create VPC**

### 3.3 Creating a VPC (AWS CLI)

```bash
# Create VPC
aws ec2 create-vpc \
    --cidr-block 10.0.0.0/16 \
    --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=my-prod-vpc}]'

# Output → VpcId: vpc-0abc123def456789

# Enable DNS hostnames (important for EC2 hostname resolution)
aws ec2 modify-vpc-attribute \
    --vpc-id vpc-0abc123def456789 \
    --enable-dns-hostnames

# Enable DNS support
aws ec2 modify-vpc-attribute \
    --vpc-id vpc-0abc123def456789 \
    --enable-dns-support

# List your VPCs
aws ec2 describe-vpcs --query 'Vpcs[*].[VpcId,CidrBlock,Tags]'
```

### 3.4 Creating a VPC with Python (Boto3)

```python
import boto3

ec2 = boto3.client('ec2', region_name='ap-south-1')

# Create VPC
vpc = ec2.create_vpc(
    CidrBlock='10.0.0.0/16',
    TagSpecifications=[{
        'ResourceType': 'vpc',
        'Tags': [{'Key': 'Name', 'Value': 'my-prod-vpc'}]
    }]
)
vpc_id = vpc['Vpc']['VpcId']
print(f"Created VPC: {vpc_id}")

# Enable DNS
ec2.modify_vpc_attribute(VpcId=vpc_id, EnableDnsHostnames={'Value': True})
ec2.modify_vpc_attribute(VpcId=vpc_id, EnableDnsSupport={'Value': True})
```

---

## 4. Subnets — Public & Private

### 4.1 What is a Subnet?

A **subnet** is a range of IP addresses within your VPC, confined to **one Availability Zone**.

```
VPC: 10.0.0.0/16  (65,536 IPs)
├── Public Subnet AZ-1:   10.0.1.0/24  (256 IPs)
├── Public Subnet AZ-2:   10.0.2.0/24  (256 IPs)
├── Private Subnet AZ-1:  10.0.3.0/24  (256 IPs)
└── Private Subnet AZ-2:  10.0.4.0/24  (256 IPs)
```

> ⚠️ AWS **reserves 5 IPs** per subnet:
> - `.0` → Network address
> - `.1` → VPC router
> - `.2` → DNS server
> - `.3` → Future use
> - `.255` → Broadcast
>
> So a /24 subnet gives you **251 usable IPs**, not 256.

### 4.2 Public vs Private Subnet

| Feature | Public Subnet | Private Subnet |
|---|---|---|
| Route to IGW | ✅ Yes | ❌ No |
| Resources get public IP | ✅ (if enabled) | ❌ No |
| Internet access (inbound) | ✅ Yes | ❌ No |
| Internet access (outbound) | ✅ Yes | ✅ Via NAT GW |
| Use cases | Load balancers, Bastion hosts | EC2 app servers, RDS databases |

### 4.3 Creating Subnets (CLI)

```bash
VPC_ID="vpc-0abc123def456789"

# Public Subnet - AZ1
aws ec2 create-subnet \
    --vpc-id $VPC_ID \
    --cidr-block 10.0.1.0/24 \
    --availability-zone ap-south-1a \
    --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=public-subnet-az1}]'

# Public Subnet - AZ2
aws ec2 create-subnet \
    --vpc-id $VPC_ID \
    --cidr-block 10.0.2.0/24 \
    --availability-zone ap-south-1b \
    --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=public-subnet-az2}]'

# Private Subnet - AZ1
aws ec2 create-subnet \
    --vpc-id $VPC_ID \
    --cidr-block 10.0.3.0/24 \
    --availability-zone ap-south-1a \
    --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=private-subnet-az1}]'

# Private Subnet - AZ2
aws ec2 create-subnet \
    --vpc-id $VPC_ID \
    --cidr-block 10.0.4.0/24 \
    --availability-zone ap-south-1b \
    --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=private-subnet-az2}]'

# Enable auto-assign public IP on public subnets
aws ec2 modify-subnet-attribute \
    --subnet-id subnet-PUBLIC_AZ1_ID \
    --map-public-ip-on-launch
```

---

## 5. Route Tables

### 5.1 What is a Route Table?

A **route table** contains a set of rules (routes) that determine where network traffic is directed.

```
Route Table: Public RT
┌─────────────────┬───────────────┬──────────┐
│ Destination     │ Target        │ Status   │
├─────────────────┼───────────────┼──────────┤
│ 10.0.0.0/16     │ local         │ Active   │  ← internal VPC traffic
│ 0.0.0.0/0       │ igw-xxxxx     │ Active   │  ← all other → internet
└─────────────────┴───────────────┴──────────┘

Route Table: Private RT
┌─────────────────┬───────────────┬──────────┐
│ Destination     │ Target        │ Status   │
├─────────────────┼───────────────┼──────────┤
│ 10.0.0.0/16     │ local         │ Active   │  ← internal VPC traffic
│ 0.0.0.0/0       │ nat-xxxxx     │ Active   │  ← all other → NAT GW
└─────────────────┴───────────────┴──────────┘
```

### 5.2 Creating Route Tables (CLI)

```bash
VPC_ID="vpc-0abc123def456789"
IGW_ID="igw-xxxxxxxxx"
NAT_GW_ID="nat-xxxxxxxxx"

# Create Public Route Table
PUBLIC_RT=$(aws ec2 create-route-table \
    --vpc-id $VPC_ID \
    --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=public-rt}]' \
    --query 'RouteTable.RouteTableId' --output text)

# Add route to Internet Gateway
aws ec2 create-route \
    --route-table-id $PUBLIC_RT \
    --destination-cidr-block 0.0.0.0/0 \
    --gateway-id $IGW_ID

# Associate with public subnets
aws ec2 associate-route-table --route-table-id $PUBLIC_RT --subnet-id subnet-PUBLIC_AZ1
aws ec2 associate-route-table --route-table-id $PUBLIC_RT --subnet-id subnet-PUBLIC_AZ2

# Create Private Route Table
PRIVATE_RT=$(aws ec2 create-route-table \
    --vpc-id $VPC_ID \
    --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=private-rt}]' \
    --query 'RouteTable.RouteTableId' --output text)

# Add route to NAT Gateway
aws ec2 create-route \
    --route-table-id $PRIVATE_RT \
    --destination-cidr-block 0.0.0.0/0 \
    --nat-gateway-id $NAT_GW_ID

# Associate with private subnets
aws ec2 associate-route-table --route-table-id $PRIVATE_RT --subnet-id subnet-PRIVATE_AZ1
aws ec2 associate-route-table --route-table-id $PRIVATE_RT --subnet-id subnet-PRIVATE_AZ2
```

---

## 6. Internet Gateway & NAT Gateway

### 6.1 Internet Gateway (IGW)

An **Internet Gateway** is a horizontally scaled, redundant, highly available VPC component that allows communication between your VPC and the internet.

- **One IGW per VPC**
- Fully managed by AWS (no bandwidth limits)
- Free — you only pay for data transfer

```bash
# Create Internet Gateway
IGW_ID=$(aws ec2 create-internet-gateway \
    --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=my-igw}]' \
    --query 'InternetGateway.InternetGatewayId' --output text)

# Attach to VPC
aws ec2 attach-internet-gateway \
    --internet-gateway-id $IGW_ID \
    --vpc-id $VPC_ID
```

### 6.2 NAT Gateway

A **NAT (Network Address Translation) Gateway** allows instances in **private subnets** to access the internet (e.g., to download packages) while preventing the internet from initiating connections to those instances.

```
Private EC2 → NAT Gateway (in public subnet) → IGW → Internet
                     ↑ response comes back
Internet → ❌ BLOCKED (cannot initiate connection to private EC2)
```

**NAT Gateway vs NAT Instance:**

| Feature | NAT Gateway | NAT Instance |
|---|---|---|
| Managed by | AWS | You |
| Availability | Highly available | Single point of failure |
| Bandwidth | Up to 100 Gbps | Instance type limited |
| Cost | ~$0.045/hr + data | EC2 cost only |
| Maintenance | None | Patching required |
| Recommendation | ✅ Production | Dev/test only |

```bash
# First, create an Elastic IP for NAT Gateway
EIP_ALLOC=$(aws ec2 allocate-address \
    --domain vpc \
    --query 'AllocationId' --output text)

# Create NAT Gateway in PUBLIC subnet
NAT_GW_ID=$(aws ec2 create-nat-gateway \
    --subnet-id subnet-PUBLIC_AZ1 \
    --allocation-id $EIP_ALLOC \
    --tag-specifications 'ResourceType=natgateway,Tags=[{Key=Name,Value=my-nat-gw}]' \
    --query 'NatGateway.NatGatewayId' --output text)

# Wait for NAT GW to become available (~60 seconds)
aws ec2 wait nat-gateway-available --nat-gateway-ids $NAT_GW_ID
echo "NAT Gateway ready: $NAT_GW_ID"
```

---

## 7. Security Groups & NACLs

### 7.1 Security Groups (SG)

Security Groups act as a **virtual firewall at the instance level**.

**Key characteristics:**
- **Stateful** — if inbound is allowed, return traffic is automatically allowed
- **Allow rules only** — no explicit deny rules
- Applied to **EC2, RDS, Lambda, ELB**, etc.
- Multiple SGs can be assigned to one instance

```
┌────────────────────────────────────────────────────┐
│  Security Group: web-server-sg                     │
│                                                    │
│  INBOUND RULES                                     │
│  ┌──────┬───────────┬─────────┬───────────────┐   │
│  │ Type │ Protocol  │  Port   │    Source      │   │
│  ├──────┼───────────┼─────────┼───────────────┤   │
│  │ HTTP │   TCP     │   80    │   0.0.0.0/0   │   │
│  │HTTPS │   TCP     │  443    │   0.0.0.0/0   │   │
│  │ SSH  │   TCP     │   22    │ 203.0.113.0/32│   │
│  └──────┴───────────┴─────────┴───────────────┘   │
│                                                    │
│  OUTBOUND RULES                                    │
│  ┌──────┬───────────┬─────────┬───────────────┐   │
│  │ All  │   All     │   All   │   0.0.0.0/0   │   │  ← default
│  └──────┴───────────┴─────────┴───────────────┘   │
└────────────────────────────────────────────────────┘
```

```bash
# Create Security Group
SG_ID=$(aws ec2 create-security-group \
    --group-name web-server-sg \
    --description "Security group for web servers" \
    --vpc-id $VPC_ID \
    --query 'GroupId' --output text)

# Allow HTTP from anywhere
aws ec2 authorize-security-group-ingress \
    --group-id $SG_ID \
    --protocol tcp --port 80 --cidr 0.0.0.0/0

# Allow HTTPS from anywhere
aws ec2 authorize-security-group-ingress \
    --group-id $SG_ID \
    --protocol tcp --port 443 --cidr 0.0.0.0/0

# Allow SSH from your IP only
aws ec2 authorize-security-group-ingress \
    --group-id $SG_ID \
    --protocol tcp --port 22 --cidr YOUR_IP/32

# Allow app servers to talk to RDS (port 5432 PostgreSQL)
# Using SG reference instead of IP range — best practice!
aws ec2 authorize-security-group-ingress \
    --group-id $RDS_SG_ID \
    --protocol tcp --port 5432 \
    --source-group $APP_SG_ID
```

### 7.2 Network ACLs (NACLs)

NACLs act as a **firewall at the subnet level**.

**Key characteristics:**
- **Stateless** — you must explicitly allow inbound AND outbound
- Supports **Allow and Deny** rules
- Rules are evaluated **in order** (lowest number first)
- Applied to entire **subnet**

```
NACL: public-subnet-nacl

INBOUND RULES:
┌──────┬──────────┬──────┬───────────────┬──────────┐
│ Rule │ Protocol │ Port │    Source     │  Action  │
├──────┼──────────┼──────┼───────────────┼──────────┤
│  100 │   TCP    │  80  │   0.0.0.0/0  │  ALLOW   │
│  110 │   TCP    │  443 │   0.0.0.0/0  │  ALLOW   │
│  120 │   TCP    │  22  │ 203.0.113.0/32│  ALLOW  │
│  130 │   TCP    │1024- │   0.0.0.0/0  │  ALLOW   │ ← ephemeral ports
│    * │   ALL    │  ALL │   0.0.0.0/0  │  DENY    │ ← default deny
└──────┴──────────┴──────┴───────────────┴──────────┘

OUTBOUND RULES:
┌──────┬──────────┬──────┬───────────────┬──────────┐
│ Rule │ Protocol │ Port │  Destination  │  Action  │
├──────┼──────────┼──────┼───────────────┼──────────┤
│  100 │   TCP    │  ALL │   0.0.0.0/0  │  ALLOW   │
│    * │   ALL    │  ALL │   0.0.0.0/0  │  DENY    │
└──────┴──────────┴──────┴───────────────┴──────────┘
```

### 7.3 SG vs NACL Comparison

| Feature | Security Group | NACL |
|---|---|---|
| Level | Instance | Subnet |
| State | Stateful | Stateless |
| Rules | Allow only | Allow + Deny |
| Rule order | All rules evaluated | Lowest number first |
| Default | Deny all inbound | Allow all |
| Use together? | ✅ Yes — defense in depth |

---

## 8. VPC Peering

### 8.1 What is VPC Peering?

VPC Peering creates a **private network connection between two VPCs** — traffic never leaves the AWS network.

```
VPC-A (10.0.0.0/16)  ←──── Peering ────→  VPC-B (10.1.0.0/16)
       ↑                                          ↑
  Dev environment                          Shared services VPC
```

**Rules:**
- CIDRs must **not overlap**
- Peering is **not transitive** (A→B and B→C does NOT mean A→C)
- Works across **regions** and **accounts**

### 8.2 Setting Up VPC Peering

```bash
# 1. Create Peering Connection
PEERING_ID=$(aws ec2 create-vpc-peering-connection \
    --vpc-id vpc-AAAA \
    --peer-vpc-id vpc-BBBB \
    --query 'VpcPeeringConnection.VpcPeeringConnectionId' \
    --output text)

# 2. Accept the Peering Connection (from the other VPC's account/region)
aws ec2 accept-vpc-peering-connection \
    --vpc-peering-connection-id $PEERING_ID

# 3. Update Route Tables in VPC-A (point to VPC-B's CIDR)
aws ec2 create-route \
    --route-table-id rtb-AAAA \
    --destination-cidr-block 10.1.0.0/16 \
    --vpc-peering-connection-id $PEERING_ID

# 4. Update Route Tables in VPC-B (point to VPC-A's CIDR)
aws ec2 create-route \
    --route-table-id rtb-BBBB \
    --destination-cidr-block 10.0.0.0/16 \
    --vpc-peering-connection-id $PEERING_ID

# 5. Update Security Groups to allow traffic from peer VPC CIDR
aws ec2 authorize-security-group-ingress \
    --group-id sg-BBBB \
    --protocol tcp --port 5432 \
    --cidr 10.0.0.0/16   # allow VPC-A to access RDS in VPC-B
```

---

## 9. Advanced Features

### 9.1 VPC Endpoints

Access AWS services **privately without Internet Gateway or NAT Gateway**. Keeps traffic within the AWS network.

**Two types:**

**Gateway Endpoint** (free) — for S3 and DynamoDB:
```bash
aws ec2 create-vpc-endpoint \
    --vpc-id $VPC_ID \
    --service-name com.amazonaws.ap-south-1.s3 \
    --route-table-ids $PRIVATE_RT
```

**Interface Endpoint** (~$0.01/hr) — for most other AWS services:
```bash
aws ec2 create-vpc-endpoint \
    --vpc-id $VPC_ID \
    --vpc-endpoint-type Interface \
    --service-name com.amazonaws.ap-south-1.secretsmanager \
    --subnet-ids subnet-PRIVATE_AZ1 subnet-PRIVATE_AZ2 \
    --security-group-ids $SG_ID
```

```
Without Endpoint: EC2 (private) → NAT GW → Internet → S3   (costs $$)
With Endpoint:    EC2 (private) → VPC Endpoint → S3         (free, faster)
```

### 9.2 AWS Transit Gateway

When you have **many VPCs** to connect, peering becomes complex (N² connections). Transit Gateway is a **hub-and-spoke** model:

```
VPC-A ──┐
VPC-B ──┤
VPC-C ──┼──→  Transit Gateway  ←── On-premises (VPN/Direct Connect)
VPC-D ──┤
VPC-E ──┘
```

```bash
# Create Transit Gateway
TGW_ID=$(aws ec2 create-transit-gateway \
    --description "My Central TGW" \
    --query 'TransitGateway.TransitGatewayId' \
    --output text)

# Attach VPC to Transit Gateway
aws ec2 create-transit-gateway-vpc-attachment \
    --transit-gateway-id $TGW_ID \
    --vpc-id $VPC_ID \
    --subnet-ids subnet-PRIVATE_AZ1 subnet-PRIVATE_AZ2
```

### 9.3 VPC Flow Logs

Capture **IP traffic information** going to/from your VPC — for monitoring, troubleshooting, and security analysis.

```bash
# Create Flow Logs to CloudWatch
aws ec2 create-flow-logs \
    --resource-type VPC \
    --resource-ids $VPC_ID \
    --traffic-type ALL \
    --log-destination-type cloud-watch-logs \
    --log-group-name /aws/vpc/flowlogs \
    --deliver-logs-permission-arn arn:aws:iam::ACCOUNT:role/FlowLogsRole

# Create Flow Logs to S3 (cheaper)
aws ec2 create-flow-logs \
    --resource-type VPC \
    --resource-ids $VPC_ID \
    --traffic-type ALL \
    --log-destination-type s3 \
    --log-destination arn:aws:s3:::my-flow-logs-bucket/vpc-logs/
```

**Flow Log format:**
```
version account-id interface-id srcaddr dstaddr srcport dstport protocol packets bytes start end action log-status

2 123456789 eni-abc123 10.0.1.5 10.0.3.15 49152 5432 6 10 1500 1620000000 1620000060 ACCEPT OK
2 123456789 eni-abc123 0.0.0.0  10.0.1.5  0     22   6 1  40   1620000000 1620000060 REJECT OK
```

### 9.4 Site-to-Site VPN

Connect your **on-premises data center** to your AWS VPC securely over the internet.

```bash
# 1. Create a Customer Gateway (your on-prem router)
CGW_ID=$(aws ec2 create-customer-gateway \
    --type ipsec.1 \
    --public-ip YOUR_ONPREM_ROUTER_IP \
    --bgp-asn 65000 \
    --query 'CustomerGateway.CustomerGatewayId' \
    --output text)

# 2. Create Virtual Private Gateway
VGW_ID=$(aws ec2 create-vpn-gateway \
    --type ipsec.1 \
    --query 'VpnGateway.VpnGatewayId' \
    --output text)

# 3. Attach to VPC
aws ec2 attach-vpn-gateway \
    --vpn-gateway-id $VGW_ID \
    --vpc-id $VPC_ID

# 4. Create VPN Connection
aws ec2 create-vpn-connection \
    --type ipsec.1 \
    --customer-gateway-id $CGW_ID \
    --vpn-gateway-id $VGW_ID
```

### 9.5 Bastion Host (Jump Box)

A secure way to SSH into private instances:

```
Your Laptop → SSH → Bastion Host (public subnet) → SSH → Private EC2
                         ↑
                   Public IP + SG: port 22 from your IP only
```

```bash
# Bastion Host Security Group
aws ec2 create-security-group \
    --group-name bastion-sg \
    --description "Bastion host SG" \
    --vpc-id $VPC_ID

# Only allow SSH from your IP
aws ec2 authorize-security-group-ingress \
    --group-id $BASTION_SG \
    --protocol tcp --port 22 \
    --cidr YOUR_IP/32

# App Server SG: only allow SSH from bastion
aws ec2 authorize-security-group-ingress \
    --group-id $APP_SG \
    --protocol tcp --port 22 \
    --source-group $BASTION_SG

# SSH via bastion (ProxyJump)
ssh -J ec2-user@BASTION_PUBLIC_IP ec2-user@PRIVATE_EC2_IP
```

---

## 10. Real-World Example — Full 3-Tier Architecture

### 🏗️ Project: Production-Grade Web Application VPC

**Architecture:**
```
Internet
    │
    ▼
[Application Load Balancer]  ← public subnets (AZ1 + AZ2)
    │
    ▼
[EC2 Auto Scaling Group]     ← private app subnets (AZ1 + AZ2)
    │
    ▼
[RDS PostgreSQL Multi-AZ]    ← private DB subnets (AZ1 + AZ2)
```

**IP Plan:**
```
VPC: 10.0.0.0/16

Public Subnets (ALB):
  10.0.1.0/24  (AZ1)
  10.0.2.0/24  (AZ2)

Private App Subnets (EC2):
  10.0.11.0/24 (AZ1)
  10.0.12.0/24 (AZ2)

Private DB Subnets (RDS):
  10.0.21.0/24 (AZ1)
  10.0.22.0/24 (AZ2)
```

### Complete Setup Script

```bash
#!/bin/bash
# ─────────────────────────────────────────────────────────
# STEP 1: Create VPC
# ─────────────────────────────────────────────────────────
VPC_ID=$(aws ec2 create-vpc \
    --cidr-block 10.0.0.0/16 \
    --query 'Vpc.VpcId' --output text)
aws ec2 create-tags --resources $VPC_ID --tags Key=Name,Value=prod-vpc
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames
echo "VPC: $VPC_ID"

# ─────────────────────────────────────────────────────────
# STEP 2: Internet Gateway
# ─────────────────────────────────────────────────────────
IGW_ID=$(aws ec2 create-internet-gateway \
    --query 'InternetGateway.InternetGatewayId' --output text)
aws ec2 attach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID
echo "IGW: $IGW_ID"

# ─────────────────────────────────────────────────────────
# STEP 3: Subnets
# ─────────────────────────────────────────────────────────
PUB_AZ1=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.1.0/24  --availability-zone ap-south-1a --query 'Subnet.SubnetId' --output text)
PUB_AZ2=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.2.0/24  --availability-zone ap-south-1b --query 'Subnet.SubnetId' --output text)
APP_AZ1=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.11.0/24 --availability-zone ap-south-1a --query 'Subnet.SubnetId' --output text)
APP_AZ2=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.12.0/24 --availability-zone ap-south-1b --query 'Subnet.SubnetId' --output text)
DB_AZ1=$(aws ec2 create-subnet  --vpc-id $VPC_ID --cidr-block 10.0.21.0/24 --availability-zone ap-south-1a --query 'Subnet.SubnetId' --output text)
DB_AZ2=$(aws ec2 create-subnet  --vpc-id $VPC_ID --cidr-block 10.0.22.0/24 --availability-zone ap-south-1b --query 'Subnet.SubnetId' --output text)

# Tag all subnets
aws ec2 create-tags --resources $PUB_AZ1 --tags Key=Name,Value=public-az1
aws ec2 create-tags --resources $PUB_AZ2 --tags Key=Name,Value=public-az2
aws ec2 create-tags --resources $APP_AZ1 --tags Key=Name,Value=app-az1
aws ec2 create-tags --resources $APP_AZ2 --tags Key=Name,Value=app-az2
aws ec2 create-tags --resources $DB_AZ1  --tags Key=Name,Value=db-az1
aws ec2 create-tags --resources $DB_AZ2  --tags Key=Name,Value=db-az2

# Auto-assign public IPs for public subnets
aws ec2 modify-subnet-attribute --subnet-id $PUB_AZ1 --map-public-ip-on-launch
aws ec2 modify-subnet-attribute --subnet-id $PUB_AZ2 --map-public-ip-on-launch

# ─────────────────────────────────────────────────────────
# STEP 4: NAT Gateway
# ─────────────────────────────────────────────────────────
EIP=$(aws ec2 allocate-address --domain vpc --query 'AllocationId' --output text)
NAT_ID=$(aws ec2 create-nat-gateway --subnet-id $PUB_AZ1 --allocation-id $EIP \
    --query 'NatGateway.NatGatewayId' --output text)
aws ec2 wait nat-gateway-available --nat-gateway-ids $NAT_ID
echo "NAT GW: $NAT_ID"

# ─────────────────────────────────────────────────────────
# STEP 5: Route Tables
# ─────────────────────────────────────────────────────────
# Public RT
PUB_RT=$(aws ec2 create-route-table --vpc-id $VPC_ID --query 'RouteTable.RouteTableId' --output text)
aws ec2 create-route --route-table-id $PUB_RT --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID
aws ec2 associate-route-table --route-table-id $PUB_RT --subnet-id $PUB_AZ1
aws ec2 associate-route-table --route-table-id $PUB_RT --subnet-id $PUB_AZ2

# Private RT (app + db)
PRIV_RT=$(aws ec2 create-route-table --vpc-id $VPC_ID --query 'RouteTable.RouteTableId' --output text)
aws ec2 create-route --route-table-id $PRIV_RT --destination-cidr-block 0.0.0.0/0 --nat-gateway-id $NAT_ID
aws ec2 associate-route-table --route-table-id $PRIV_RT --subnet-id $APP_AZ1
aws ec2 associate-route-table --route-table-id $PRIV_RT --subnet-id $APP_AZ2
aws ec2 associate-route-table --route-table-id $PRIV_RT --subnet-id $DB_AZ1
aws ec2 associate-route-table --route-table-id $PRIV_RT --subnet-id $DB_AZ2

# ─────────────────────────────────────────────────────────
# STEP 6: Security Groups
# ─────────────────────────────────────────────────────────
# ALB Security Group
ALB_SG=$(aws ec2 create-security-group --group-name alb-sg \
    --description "ALB Security Group" --vpc-id $VPC_ID --query 'GroupId' --output text)
aws ec2 authorize-security-group-ingress --group-id $ALB_SG --protocol tcp --port 80  --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id $ALB_SG --protocol tcp --port 443 --cidr 0.0.0.0/0

# App Server Security Group
APP_SG=$(aws ec2 create-security-group --group-name app-sg \
    --description "App Server Security Group" --vpc-id $VPC_ID --query 'GroupId' --output text)
# Allow traffic from ALB only
aws ec2 authorize-security-group-ingress --group-id $APP_SG \
    --protocol tcp --port 8080 --source-group $ALB_SG

# RDS Security Group
RDS_SG=$(aws ec2 create-security-group --group-name rds-sg \
    --description "RDS Security Group" --vpc-id $VPC_ID --query 'GroupId' --output text)
# Allow PostgreSQL from App servers only
aws ec2 authorize-security-group-ingress --group-id $RDS_SG \
    --protocol tcp --port 5432 --source-group $APP_SG

echo "Setup Complete!"
echo "VPC: $VPC_ID | IGW: $IGW_ID | NAT: $NAT_ID"
echo "ALB SG: $ALB_SG | App SG: $APP_SG | RDS SG: $RDS_SG"
```

### Terraform Version (IaC)

```hcl
# vpc.tf — Production VPC with Terraform

terraform {
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }
}

provider "aws" {
  region = "ap-south-1"
}

# ── VPC ────────────────────────────────────────────────────
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true
  tags = { Name = "prod-vpc" }
}

# ── INTERNET GATEWAY ───────────────────────────────────────
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
  tags   = { Name = "prod-igw" }
}

# ── PUBLIC SUBNETS ─────────────────────────────────────────
resource "aws_subnet" "public" {
  count                   = 2
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.${count.index + 1}.0/24"
  availability_zone       = data.aws_availability_zones.available.names[count.index]
  map_public_ip_on_launch = true
  tags = { Name = "public-${count.index + 1}" }
}

# ── PRIVATE APP SUBNETS ────────────────────────────────────
resource "aws_subnet" "app" {
  count             = 2
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.${count.index + 11}.0/24"
  availability_zone = data.aws_availability_zones.available.names[count.index]
  tags = { Name = "app-${count.index + 1}" }
}

# ── PRIVATE DB SUBNETS ─────────────────────────────────────
resource "aws_subnet" "db" {
  count             = 2
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.${count.index + 21}.0/24"
  availability_zone = data.aws_availability_zones.available.names[count.index]
  tags = { Name = "db-${count.index + 1}" }
}

# ── NAT GATEWAY ────────────────────────────────────────────
resource "aws_eip" "nat" {
  domain = "vpc"
}

resource "aws_nat_gateway" "main" {
  allocation_id = aws_eip.nat.id
  subnet_id     = aws_subnet.public[0].id
  tags          = { Name = "prod-nat" }
  depends_on    = [aws_internet_gateway.main]
}

# ── ROUTE TABLES ───────────────────────────────────────────
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }
  tags = { Name = "public-rt" }
}

resource "aws_route_table" "private" {
  vpc_id = aws_vpc.main.id
  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.main.id
  }
  tags = { Name = "private-rt" }
}

resource "aws_route_table_association" "public" {
  count          = 2
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}

resource "aws_route_table_association" "private" {
  count          = 2
  subnet_id      = aws_subnet.app[count.index].id
  route_table_id = aws_route_table.private.id
}

data "aws_availability_zones" "available" {
  state = "available"
}

# ── OUTPUTS ────────────────────────────────────────────────
output "vpc_id"             { value = aws_vpc.main.id }
output "public_subnet_ids"  { value = aws_subnet.public[*].id }
output "app_subnet_ids"     { value = aws_subnet.app[*].id }
output "db_subnet_ids"      { value = aws_subnet.db[*].id }
```

---

## 11. Best Practices

### ✅ Design
- Always use **multiple AZs** (minimum 2) for high availability
- Separate **public, app, and DB** tiers into distinct subnets
- Plan your **CIDR ranges** upfront — they can't easily be changed
- Use `/16` for VPC, `/24` for subnets — gives room to grow
- Leave room in your IP plan for future subnets

### ✅ Security
- **Never put databases in public subnets**
- Use **Security Groups over NACLs** as your primary control (easier to manage)
- Apply **least privilege** — only open necessary ports
- Reference **SG IDs** (not CIDRs) for inter-service rules
- Enable **VPC Flow Logs** — essential for debugging and auditing
- Use **VPC Endpoints** to keep AWS service traffic off the internet

### ✅ Connectivity
- Use **NAT Gateway** (not NAT instance) for production
- For many VPCs, use **Transit Gateway** (not a mesh of peering)
- Use **Bastion Host or AWS SSM Session Manager** instead of public IPs on EC2
- Use **AWS Direct Connect** for consistent, high-bandwidth on-premises connectivity

### ✅ Cost
- NAT Gateway charges: ~$0.045/hr + $0.045/GB — minimize unnecessary outbound traffic
- Use **VPC Endpoints for S3/DynamoDB** (free, saves NAT costs)
- One NAT Gateway per AZ for HA — balance cost vs. resilience
- Delete unused **Elastic IPs** — they cost money when not attached

---

## 12. Quick Reference Cheat Sheet

```bash
# ── VPC ───────────────────────────────────────────────────
aws ec2 create-vpc --cidr-block 10.0.0.0/16
aws ec2 describe-vpcs
aws ec2 delete-vpc --vpc-id vpc-xxx

# ── SUBNET ────────────────────────────────────────────────
aws ec2 create-subnet --vpc-id vpc-xxx --cidr-block 10.0.1.0/24 --availability-zone us-east-1a
aws ec2 describe-subnets --filters Name=vpc-id,Values=vpc-xxx
aws ec2 delete-subnet --subnet-id subnet-xxx

# ── INTERNET GATEWAY ──────────────────────────────────────
aws ec2 create-internet-gateway
aws ec2 attach-internet-gateway --internet-gateway-id igw-xxx --vpc-id vpc-xxx
aws ec2 detach-internet-gateway --internet-gateway-id igw-xxx --vpc-id vpc-xxx
aws ec2 delete-internet-gateway --internet-gateway-id igw-xxx

# ── NAT GATEWAY ───────────────────────────────────────────
aws ec2 allocate-address --domain vpc
aws ec2 create-nat-gateway --subnet-id subnet-xxx --allocation-id eipalloc-xxx
aws ec2 delete-nat-gateway --nat-gateway-id nat-xxx

# ── ROUTE TABLE ───────────────────────────────────────────
aws ec2 create-route-table --vpc-id vpc-xxx
aws ec2 create-route --route-table-id rtb-xxx --destination-cidr-block 0.0.0.0/0 --gateway-id igw-xxx
aws ec2 associate-route-table --route-table-id rtb-xxx --subnet-id subnet-xxx
aws ec2 describe-route-tables --filters Name=vpc-id,Values=vpc-xxx

# ── SECURITY GROUP ────────────────────────────────────────
aws ec2 create-security-group --group-name my-sg --description "desc" --vpc-id vpc-xxx
aws ec2 authorize-security-group-ingress --group-id sg-xxx --protocol tcp --port 80 --cidr 0.0.0.0/0
aws ec2 revoke-security-group-ingress --group-id sg-xxx --protocol tcp --port 80 --cidr 0.0.0.0/0
aws ec2 describe-security-groups --filters Name=vpc-id,Values=vpc-xxx
aws ec2 delete-security-group --group-id sg-xxx

# ── VPC PEERING ───────────────────────────────────────────
aws ec2 create-vpc-peering-connection --vpc-id vpc-AAA --peer-vpc-id vpc-BBB
aws ec2 accept-vpc-peering-connection --vpc-peering-connection-id pcx-xxx
aws ec2 describe-vpc-peering-connections

# ── FLOW LOGS ─────────────────────────────────────────────
aws ec2 create-flow-logs --resource-type VPC --resource-ids vpc-xxx \
    --traffic-type ALL --log-destination-type s3 \
    --log-destination arn:aws:s3:::my-bucket/flow-logs/
aws ec2 describe-flow-logs
aws ec2 delete-flow-logs --flow-log-ids fl-xxx
```

---

## Summary

```
VPC Learning Path:
┌────────────────────────────────────────────────────────────────┐
│  BASICS       → VPC, CIDR, Subnets (Public & Private)         │
│  ROUTING      → Route Tables, IGW, NAT Gateway                │
│  SECURITY     → Security Groups, NACLs, Bastion Host          │
│  CONNECTIVITY → VPC Peering, Transit Gateway, VPN             │
│  ADVANCED     → VPC Endpoints, Flow Logs, Direct Connect      │
│  PRODUCTION   → Full 3-tier architecture (CLI + Terraform)    │
└────────────────────────────────────────────────────────────────┘
```

> **Next Steps:** Explore **AWS ELB** (Load Balancers in your VPC), **AWS PrivateLink** (expose services privately), and **AWS Network Firewall** (advanced traffic inspection).

---

*Document created for learning purposes. Always refer to the [official AWS VPC documentation](https://docs.aws.amazon.com/vpc/) for the latest information.*
