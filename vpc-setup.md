# VPC Setup

## VPC Details
- Name: my-vpc
- CIDR: 10.0.0.0/16

## Subnets
- Public Subnet:  10.0.1.0/24
- Private Subnet: 10.0.2.0/24

## Internet Gateway
- Name: my-igw
- Attached to: my-vpc

## Route Table
- Name: public-rt
- Route: 0.0.0.0/0 -> my-igw
- Associated with: public-subnet
