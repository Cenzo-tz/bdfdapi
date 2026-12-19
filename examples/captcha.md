# Captcha image

Trigger: `!captcha`

```
$var[code;$randomText[6]]
$image[https://www.bdfdapi.xyz/api/captcha?code=$var[code]]
```

Store `$var[code]` for the user (e.g. with `$setUserVar`) and compare it with their next message to verify them.
Full parameter list: https://bdfdapi.xyz/docs/captcha
