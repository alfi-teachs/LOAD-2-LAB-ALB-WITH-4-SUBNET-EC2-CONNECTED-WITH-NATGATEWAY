# Architecture Overview
1 VPC

2 Availability Zones: ap-south-1a, ap-south-1b

4 Subnets:

2 Public (one per AZ)

2 Private (one per AZ)

1 Internet Gateway

2 NAT Gateways (one per AZ)

3 Route Tables

2 EC2 instances (private)

1 Application Load Balancer (ALB)

1 Target Group

# 🏗️ Step 1: Create VPC

Name: my-vpc

CIDR: 10.0.0.0/16

# 🌐 Step 2: Create Subnets

Public Subnets

Public-1A → 10.0.1.0/24 (ap-south-1a)

Public-1B → 10.0.2.0/24 (ap-south-1b)

Private Subnets

Private-1A → 10.0.3.0/24 (ap-south-1a)

Private-1B → 10.0.4.0/24 (ap-south-1b)

👉 Enable Auto-assign Public IP for public subnets only

# 🌍 Step 3: Internet Gateway

Create IGW → my-igw

Attach to VPC

# 📡 Step 4: Route Tables (3 Total)

1. Public Route Table
   
Name: public-rt

Route:

0.0.0.0/0 → Internet Gateway (my-igw)

Associate:

Public-1A

Public-1B

2. Private Route Table AZ-1A
   
Name: private-rt-1a

Route:

0.0.0.0/0 → NAT Gateway (nat-1a)

Associate:

Private-1A

3. Private Route Table AZ-1B
   
Name: private-rt-1b

Route:

0.0.0.0/0 → NAT Gateway (nat-1b)

Associate:

Private-1B

# 🔁 Step 5: NAT Gateways

NAT-1A

Create in Public-1A

Attach Elastic IP


NAT-1B

Create in Public-1B

Attach Elastic IP

# 🖥️ Step 6: Launch EC2 Instances (Private)

Launch 2 EC2 instances:

One in Private-1A

One in Private-1B

advance setting 

# user data
```bash
#!/bin/bash
sudo yum install httpd -y

sudo sysytemctl start httpd

sudo systmectl enable httpd

echo "aws website hosting 1 " > /var/www/html/index.html

```
# Important:

No public IP

Security group:

Allow HTTP (80) from ALB

Allow SSH (22) (via Bastion if needed)

# ⚖️ Step 7: Create Application Load Balancer (ALB)

Type: Application Load Balancer

Scheme: Internet-facing

Subnets:

Public-1A

Public-1B

Security Group:

Allow HTTP (80) from anywhere

# 🎯 Step 8: Target Group

Name: tg-web

Target type: Instance

Protocol: HTTP

Port: 80

Health check path: /

👉 Register:

EC2 in Private-1A

EC2 in Private-1B

🔗 Step 9: Attach Target Group to ALB

Listener: HTTP (80)

Forward to: tg-web

# ✅ Final Flow (Very Important)

Internet → ALB

ALB → Target Group

Target Group → Private EC2

Private EC2 → Internet (via NAT Gateway)

# 🔍 Quick Validation

Open ALB DNS in browser

You should see responses from both EC2 instance
