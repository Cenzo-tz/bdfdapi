# Reminder

Trigger: `!remind`

```
$httpPost[https://www.bdfdapi.xyz/api/remind;{"botToken":"YOUR_BOT_TOKEN","authorID":"$authorID","message":"$message","minutes":60}]
Reminder set! I'll DM you in 60 minutes.
```

⚠️ Never share your bot token. It is stored only until the reminder is delivered, then deleted.
Full parameter list: https://bdfdapi.xyz/docs/remind
