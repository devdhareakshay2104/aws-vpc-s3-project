# Security Notes

## Principle of Least Privilege
IAM policy grants only required permissions:
- GetObject: read files
- PutObject: write files
- Delete: DENIED

## Security Group
- Only port 22 SSH is open
- All other ports blocked by default

## Key Pair
- RSA key pair used for SSH
- .pem converted to .ppk for PuTTY
- Private key never shared
