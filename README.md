# Two-Tier Architecture in AWS using Terraform
Deploying Two-Tier Architecture in AWS using Terraform
What is Two-Tier Architecture?

AWS Two-Tier Architecture is a cloud deployment pattern often used for web applications, consisting of two main tiers:

Web Server Tier:
Load Balancers: Distribute incoming traffic across multiple web servers to enhance performance and availability. AWS offers Application Load Balancers and Network Load Balancers.

1.Web Servers: Serves web pages and handle user requests. They manage static content (HTML, CSS, JavaScript) and execute dynamic content (e.g., PHP, Python).

2.Database Tier:
Database Server: Stores and manages the application’s data. AWS offers various database services, including Amazon RDS, DynamoDB, and Aurora.
Storage: Supports the database with storage options like Amazon EBS, S3, and EFS.

These tiers are often separated by a firewall or security group for added security, providing scalability, fault tolerance, and clear separation between the web and database layers.

Deploying Two-Tier Architecture in AWS using Terraform
In this post,I will use terraform to deploy two-tier architecture which has client and database layer.

Two-Tier Architecture Diagram:

<img width="800" height="627" alt="image" src="https://github.com/user-attachments/assets/78c8ead9-8b31-4b49-a02a-a8ceda5ef7f0" />
It has the following components:

VPC with CIDR 10.0.0.0/16

2 public subnets and 2 private subnets with CIDR 10.0.0.0/18 and 10.0.64.0/18 in different availability zones for high availability

Depoly RDS MySQL instance

Application load balancer to direct traffic to public subnets.

Deploy one EC2 instance in each public subnet for high availability

Internet Gateway and Elastic IPs for EC2 instance.

1.Create provider.tf file

It is the configuration file that specifies the cloud providers like AWS,Azure,Google and provider plugin is responsible for communicating with API of the cloud provider for creating,updating or deleting resources.

  ```
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~>4"
    }
  }
}
  

provider "aws" {
  region  = "ap-southeast-1"
}
```
2.Create network resources.tf file

This file contains the configuration of the network infrastructure which is Virtual private cloud(VPC) .VPC is an isolated environment with 2 public subnets and 2 private subnets.Public subnet can allow the inbound traffic from internet while private subnets allow inbound traffic from within vpc,Internet gateway to connect to internet and allow the traffic to flow in between the VPC,and this also includes configuration route tables and their associations for routing traffic in between subnets within vpc.Load balancers is created to distribute the incoming traffic across multiple instances within a VPC.

RDS Subnet Group defines which subnets within the VPC are used by your RDS instances. This ensures that the database instances are placed in specific availability zones and are isolated from other resources
```
# VPC
resource "aws_vpc" "two-tier-vpc" {
  cidr_block = "10.0.0.0/16"
  tags = {
    Name = "two-tier-vpc"
  }
}

# Public Subnets 
resource "aws_subnet" "two-tier-pub-sub-1" {
  vpc_id            = aws_vpc.two-tier-vpc.id
  cidr_block        = "10.0.0.0/18"
  availability_zone = "ap-southeast-1a"
  map_public_ip_on_launch = "true"

  tags = {
    Name = "two-tier-pub-sub-1"
  }
}

resource "aws_subnet" "two-tier-pub-sub-2" {
  vpc_id            = aws_vpc.two-tier-vpc.id
  cidr_block        = "10.0.64.0/18"
  availability_zone = "ap-southeast-1b"
  map_public_ip_on_launch = "true"
  tags = {
    Name = "two-tier-pub-sub-2"
  }
}

# Private Subnets
resource "aws_subnet" "two-tier-pvt-sub-1" {
  vpc_id                  = aws_vpc.two-tier-vpc.id
  cidr_block              = "10.0.128.0/18"
  availability_zone       = "ap-southeast-1a"
  map_public_ip_on_launch = false
  tags = {
    Name = "two-tier-pvt-sub-1"
  }
}
resource "aws_subnet" "two-tier-pvt-sub-2" {
  vpc_id                  = aws_vpc.two-tier-vpc.id
  cidr_block              = "10.0.192.0/18"
  availability_zone       = "ap-southeast-1b"
  map_public_ip_on_launch = false
  tags = {
    Name = "two-tier-pvt-sub-2"
  }
}

# Internet Gateway
resource "aws_internet_gateway" "two-tier-igw" {
  tags = {
    Name = "two-tier-igw"
  }
  vpc_id = aws_vpc.two-tier-vpc.id
}

# Route Table
resource "aws_route_table" "two-tier-rt" {
  tags = {
    Name = "two-tier-rt"
  }
  vpc_id = aws_vpc.two-tier-vpc.id
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.two-tier-igw.id
  }
}

# Route Table Association
resource "aws_route_table_association" "two-tier-rt-as-1" {
  subnet_id      = aws_subnet.two-tier-pub-sub-1.id
  route_table_id = aws_route_table.two-tier-rt.id
}

resource "aws_route_table_association" "two-tier-rt-as-2" {
  subnet_id      = aws_subnet.two-tier-pub-sub-2.id
  route_table_id = aws_route_table.two-tier-rt.id
}


# Create Load balancer
resource "aws_lb" "two-tier-lb" {
  name               = "two-tier-lb"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.two-tier-alb-sg.id]
  subnets            = [aws_subnet.two-tier-pub-sub-1.id, aws_subnet.two-tier-pub-sub-2.id]

  tags = {
    Environment = "two-tier-lb"
  }
}

resource "aws_lb_target_group" "two-tier-lb-tg" {
  name     = "two-tier-lb-tg"
  port     = 80
  protocol = "HTTP"
  vpc_id   = aws_vpc.two-tier-vpc.id
}

# Create Load Balancer listener
resource "aws_lb_listener" "two-tier-lb-listner" {
  load_balancer_arn = aws_lb.two-tier-lb.arn
  port              = "80"
  protocol          = "HTTP"
  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.two-tier-lb-tg.arn
  }
}

# Create Target group
resource "aws_lb_target_group" "two-tier-loadb_target" {
  name       = "target"
  depends_on = [aws_vpc.two-tier-vpc]
  port       = "80"
  protocol   = "HTTP"
  vpc_id     = aws_vpc.two-tier-vpc.id

}

resource "aws_lb_target_group_attachment" "two-tier-tg-attch-1" {
  target_group_arn = aws_lb_target_group.two-tier-loadb_target.arn
  target_id        = aws_instance.two-tier-web-server-1.id
  port             = 80
}
resource "aws_lb_target_group_attachment" "two-tier-tg-attch-2" {
  target_group_arn = aws_lb_target_group.two-tier-loadb_target.arn
  target_id        = aws_instance.two-tier-web-server-2.id
  port             = 80
}

# Subnet group database
resource "aws_db_subnet_group" "two-tier-db-sub" {
  name       = "two-tier-db-sub"
  subnet_ids = [aws_subnet.two-tier-pvt-sub-1.id, aws_subnet.two-tier-pvt-sub-2.id]
}

```
3.Create security resources.tf file

The security_resources.tf file in Terraform is essential for setting up security measures for your application. It typically includes the configuration of security groups for both EC2 instances and load balancers.

-EC2 Security Group: Defines rules for inbound and outbound traffic, specifying which ports and protocols are allowed. For example, ports 80 (HTTP) and 22 (SSH) might be open to allow web traffic and SSH access.

- Load Balancer Security Group: Specifies rules that control traffic flow from the load balancer to EC2 instances within the VPC.

Proper configuration of this file is crucial to securing your application, controlling traffic flow, and minimizing security risks. It helps ensure compliance with regulations and standards.

```
# Security Group
resource "aws_security_group" "two-tier-ec2-sg" {
  name        = "two-tier-ec2-sg"
  description = "Allow traffic from VPC"
  vpc_id      = aws_vpc.two-tier-vpc.id
  depends_on = [
    aws_vpc.two-tier-vpc
  ]

  ingress {
    from_port = "0"
    to_port   = "0"
    protocol  = "-1"
  }
  ingress {
    from_port   = "80"
    to_port     = "80"
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  ingress {
    from_port   = "22"
    to_port     = "22"
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  egress {
    from_port   = "0"
    to_port     = "0"
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "two-tier-ec2-sg"
  }
}

# Load balancer security group
resource "aws_security_group" "two-tier-alb-sg" {
  name        = "two-tier-alb-sg"
  description = "load balancer security group"
  vpc_id      = aws_vpc.two-tier-vpc.id
  depends_on = [
    aws_vpc.two-tier-vpc
  ]


  ingress {
    from_port   = "0"
    to_port     = "0"
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
  egress {
    from_port   = "0"
    to_port     = "0"
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }


  tags = {
    Name = "two-tier-alb-sg"
  }
}

# Database tier Security gruop
resource "aws_security_group" "two-tier-db-sg" {
  name        = "two-tier-db-sg"
  description = "allow traffic from internet"
  vpc_id      = aws_vpc.two-tier-vpc.id

  ingress {
    from_port       = 3306
    to_port         = 3306
    protocol        = "tcp"
    security_groups = [aws_security_group.two-tier-ec2-sg.id]
    cidr_blocks     = ["0.0.0.0/0"]
  }

  ingress {
    from_port       = 22
    to_port         = 22
    protocol        = "tcp"
    security_groups = [aws_security_group.two-tier-ec2-sg.id]
    cidr_blocks     = ["10.0.0.0/16"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

4. Create ec2-resources.tf file
The ec2-resources.tf file in Terraform is responsible for defining and provisioning EC2 instances in an AWS environment. It typically includes:

- EC2 Instances: Configures two EC2 instances with specific instance types and an AMI that determines the operating system and software required, including an NGINX web server.

- Elastic IPs: Allocates two Elastic IPs to provide static public IP addresses for the EC2 instances, useful for DNS records or firewall configurations.

- NGINX Configuration: Ensures the EC2 instances are set up with NGINX to serve web pages.

This file is crucial for ensuring that EC2 instances are properly configured with the necessary software, network settings, and static IP addresses.
```
# Public subnet EC2 instance 1
resource "aws_instance" "two-tier-web-server-1" {
  ami             = "ami-064eb0bee0c5402c5"
  instance_type   = "t2.micro"
  security_groups = [aws_security_group.two-tier-ec2-sg.id]
  subnet_id       = aws_subnet.two-tier-pub-sub-1.id
  key_name   = "two-tier-key"

  tags = {
    Name = "two-tier-web-server-1"
  }

  user_data = <<-EOF
#!/bin/bash
sudo yum update -y
sudo amazon-linux-extras install nginx1 -y 
sudo systemctl enable nginx
sudo systemctl start nginx
EOF
}

# Public subnet  EC2 instance 2
resource "aws_instance" "two-tier-web-server-2" {
  ami             = "ami-064eb0bee0c5402c5"
  instance_type   = "t2.micro"
  security_groups = [aws_security_group.two-tier-ec2-sg.id]
  subnet_id       = aws_subnet.two-tier-pub-sub-2.id
  key_name   = "two-tier-key"

  tags = {
    Name = "two-tier-web-server-2"
  }

  user_data = <<-EOF
#!/bin/bash
sudo yum update -y
sudo amazon-linux-extras install nginx1 -y 
sudo systemctl enable nginx
sudo systemctl start nginx
EOF
}

#EIP

resource "aws_eip" "two-tier-web-server-1-eip" {
  vpc = true

  instance                  = aws_instance.two-tier-web-server-1.id
  depends_on                = [aws_internet_gateway.two-tier-igw]
}

resource "aws_eip" "two-tier-web-server-2-eip" {
  vpc = true

  instance                  = aws_instance.two-tier-web-server-2.id
  depends_on                = [aws_internet_gateway.two-tier-igw]
}
```
5. Create db-resources.tf file

The db-resources.tf file in Terraform is responsible for provisioning an RDS database in AWS, typically a MySQL instance. It includes configurations for the database instance class, allocated storage, and backup settings, such as the desired backup window and retention period.

Proper configuration of this file is crucial for optimizing the RDS instance for performance, durability, and availability. By setting the right instance class, storage type, and backup policies, the db-resources.tf file ensures the reliability and scalability of your application while minimizing the risk of data loss.
```
# RDS MYSQL database
resource "aws_db_instance" "two-tier-db-1" {
  allocated_storage           = 5
  storage_type                = "gp2"
  engine                      = "mysql"
  engine_version              = "5.7"
  instance_class              = "db.t3.micro"
  db_subnet_group_name        = "two-tier-db-sub"
  vpc_security_group_ids      = [aws_security_group.two-tier-db-sg.id]
  parameter_group_name        = "default.mysql5.7"
  db_name                     = "two_tier_db1"
  username                    = "admin"
  password                    = "password"
  allow_major_version_upgrade = true
  auto_minor_version_upgrade  = true
  backup_retention_period     = 35
  backup_window               = "22:00-23:00"
  maintenance_window          = "Sat:00:00-Sat:03:00"
  multi_az                    = false
  skip_final_snapshot         = true
}
```
<img width="217" height="290" alt="image" src="https://github.com/user-attachments/assets/7e82b190-87b9-4a7f-95ee-3ace05d1db2d" />
Terraform Init:Initializes a Terraform working directory.Downloads the necessary provider plugins, sets up the backend for storing the state, and prepares the environment for further Terraform operations.

<img width="800" height="271" alt="image" src="https://github.com/user-attachments/assets/fce0f43f-3a23-4be2-93b4-afe13aed9297" />
Terraform Plan:Creates an execution plan and shows what resources terraform will create,modify or delete when appiled.

terraform plan
<img width="800" height="213" alt="image" src="https://github.com/user-attachments/assets/05582430-6d29-41e7-8066-6f12f994d02f" />
Terraform Apply:Used to apply the terraform configuration and create or modify resources in target environment.
<img width="800" height="255" alt="image" src="https://github.com/user-attachments/assets/9d1d7fa3-8dc2-4791-a476-4209cd739b54" />
Terraform Destroy:This command is used to destroy all the created resources.
<img width="800" height="212" alt="image" src="https://github.com/user-attachments/assets/82cd3059-c449-49d8-9b2d-0a2a22514c8f" />

Here are all the resources created by terraform:

VPC
<img width="800" height="341" alt="image" src="https://github.com/user-attachments/assets/f06ac97a-f55a-484a-a4ba-e803dd4aa073" />

EC2

<img width="800" height="165" alt="image" src="https://github.com/user-attachments/assets/7ba01370-86ef-4bff-99ed-376465814cfe" />

LoadBalancer

<img width="800" height="160" alt="image" src="https://github.com/user-attachments/assets/3f543d11-9c41-41c0-bd88-9e9d50138c65" />
Target Group

<img width="800" height="418" alt="image" src="https://github.com/user-attachments/assets/f1283762-d9fc-49bb-bbfe-5049cfb6f56a" />
RDS MYSQL Database

<img width="800" height="141" alt="image" src="https://github.com/user-attachments/assets/1b6cbb8d-e4e7-4141-8b20-74085827620c" />

EC2 NGINX web server is also working fine

web server-1

<img width="800" height="173" alt="image" src="https://github.com/user-attachments/assets/17d8bb32-09fb-4030-8162-7584de8ae1ee" />

<img width="800" height="185" alt="image" src="https://github.com/user-attachments/assets/a1818af8-382e-44ab-9c0d-f74ce255dc0e" />
Security Groups

<img width="800" height="217" alt="image" src="https://github.com/user-attachments/assets/0e7a44ec-bf42-4ac5-bcfb-1524157b6277" />





