# Test Results

## IAM User: s3-test-user
## Policy: S3LogAccessPolicy

| Test          | Action       | Result       |
|---------------|--------------|--------------|
| List bucket   | s3:List      | SUCCESS      |
| Download file | s3:GetObject | SUCCESS      |
| Upload file   | s3:PutObject | SUCCESS      |
| Delete file   | s3:Delete    | ACCESS DENIED|

## Conclusion
Policy correctly allows only GetObject and PutObject.
Delete is blocked as expected confirming least privilege.
