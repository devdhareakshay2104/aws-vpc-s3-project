# S3 Commands

## Install AWS CLI v2
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

## S3 Operations
aws s3 ls s3://aws-log-bucket-akshay/
aws s3 cp s3://aws-log-bucket-akshay/app.log .
aws s3 cp ec2-upload.log s3://aws-log-bucket-akshay/
aws s3 rm s3://aws-log-bucket-akshay/app.log
