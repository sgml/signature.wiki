## Error Message Query
```
fields @timestamp, @message
| sort @timestamp desc
| filter @message like /ERROR/
| limit 20
```

## FAQs / Knowledge Center
* https://aws.amazon.com/premiumsupport/knowledge-center/lambda-function-retry-timeout-sdk/
* https://aws.amazon.com/premiumsupport/knowledge-center/lambda-sqs-scaling/
* https://aws.amazon.com/premiumsupport/knowledge-center/ses-resolve-account-review-pause/
* https://aws.amazon.com/premiumsupport/knowledge-center/cognito-user-pools-identity-pools/
* https://aws.amazon.com/premiumsupport/knowledge-center/decode-verify-cognito-json-token/
* https://aws.amazon.com/premiumsupport/knowledge-center/troubleshoot-iam-account-activity/
* https://aws.amazon.com/premiumsupport/knowledge-center/iam-s3-user-specific-folder/
* https://aws.amazon.com/premiumsupport/faqs/