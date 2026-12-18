# Random quote

Trigger: `!quote`

```
$httpGet[https://bdfdapi.xyz/api/quote]
$httpResult[quotes;0;text]
— $httpResult[quotes;0;author]
```

Docs: https://bdfdapi.xyz/docs/quote
