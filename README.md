# AWS VPC Infrastructure with EC2 and S3 Integration using IAM Roles
A complete AWS infrastructure project by Akshay Devdhare

## Project Overview
- VPC with Public and Private Subnets
- EC2 Ubuntu instance with PuTTY SSH access
- S3 Bucket for log file storage
- IAM Role with GetObject and PutObject
- IAM User access verification

## Architecture
- VPC CIDR: 10.0.0.0/16
- Public Subnet: 10.0.1.0/24 (EC2 lives here)
- Private Subnet: 10.0.2.0/24 (isolated)
- Internet Gateway: routes public traffic
- Route Table: 0.0.0.0/0 to IGW
## Architecture Diagram
![AWS Architecture](images/architecture-diagram.png)

## Tools Used
- AWS VPC, EC2, S3, IAM
- PuTTY for SSH
- AWS CLI v2
- Git and GitHub

## Author
Akshay Devdhare
Project completed successfully on AWS Free Tier
