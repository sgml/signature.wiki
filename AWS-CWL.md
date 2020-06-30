## Error Message Query
```
fields @timestamp, @message
| sort @timestamp desc
| filter @message like /ERROR/
| limit 20
```