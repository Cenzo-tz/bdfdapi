# BdfdAPI

**Free API for [Bot Designer for Discord](https://botdesignerdiscord.com) (BDFD) developers.**
Cards, captcha, transcripts, quotes and reminders — no API key, no signup. Just call the endpoint from your BDFD command.

🌐 **Website & docs:** https://bdfdapi.xyz
💬 **Support server:** https://discord.gg/2uhpTR6CZD
📖 **Guide:** https://bdfdapi.xyz/guide
🛠️ **Visual card builder:** https://bdfdapi.xyz/builder

![BdfdAPI](https://www.bdfdapi.xyz/api/welcome?username=BdfdAPI&message=Free%20API%20for%20BDFD%20developers&avatar=https://cdn.discordapp.com/embed/avatars/0.png&serverName=bdfdapi.xyz)

## Endpoints

| Endpoint | What it does | Docs |
|---|---|---|
| `GET /api/welcome` | Welcome / goodbye cards (10 themes, custom backgrounds) | [docs](https://bdfdapi.xyz/docs/welcome) |
| `GET /api/rank` | Rank / level cards with XP progress bar | [docs](https://bdfdapi.xyz/docs/rank) |
| `GET /api/leaderboard` | Leaderboard cards with medals and XP bars | [docs](https://bdfdapi.xyz/docs/leaderboard) |
| `GET /api/captcha` | Captcha images + banner images | [docs](https://bdfdapi.xyz/docs/captcha) |
| `POST /api/transcript` | Ticket / channel transcripts as a shareable web page | [docs](https://bdfdapi.xyz/docs/transcript) |
| `GET /api/quote` | Random quotes | [docs](https://bdfdapi.xyz/docs/quote) |
| `POST /api/remind` | Bot-token reminders (DM or channel, repeat support) | [docs](https://bdfdapi.xyz/docs/remind) |
| `GET /api/stats` | Live API status and usage | [status](https://bdfdapi.xyz/status) |

## Quick start (BDFD)

Welcome card when a member joins — trigger `$onJoined`:

```
$image[https://bdfdapi.xyz/api/welcome?username=$username&avatar=$authorAvatar&message=Welcome%20to%20the%20server!&serverName=$serverName]
```

Rank card command — trigger `!rank`:

```
$image[https://bdfdapi.xyz/api/rank?username=$username&avatar=$authorAvatar&level=5&currentXP=350&requiredXP=1000]
```

More copy-paste commands in [`examples/`](examples/).

## Why BdfdAPI?

- **No API key** — every endpoint is open, rate limits are generous
- **Built for BDFD** — parameters and examples are written for BDScript, not generic REST
- **Customisable cards** — themes, colours, custom background images, status dots, tags
- **Visual builder** — design your card in the browser, copy the URL
- **Free** — supported by ads and donations

## Support

- Docs: https://bdfdapi.xyz/docs
- Discord: https://discord.gg/2uhpTR6CZD
- Email: cenzo.business@gmail.com

If BdfdAPI helps your bot, a ⭐ on this repo helps other BDFD developers find it.

---

Made by [Cenzo](https://github.com/Cenzo-tz) · Not affiliated with Discord Inc. or Bot Designer for Discord.
