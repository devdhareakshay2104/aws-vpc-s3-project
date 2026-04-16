# IAM Role Setup

## Role Details
- Name: EC2-S3-Role
- Trusted Entity: EC2 Service
- Policy: S3LogAccessPolicy

## Permissions
- s3:GetObject  - Download files from S3
- s3:PutObject  - Upload files to S3
- s3:ListBucket - List files in S3

## How to Attach
EC2 Console -> Instance -> Actions -> Security -> Modify IAM Role
