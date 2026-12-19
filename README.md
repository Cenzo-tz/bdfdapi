<div align="center">

# BdfdAPI

**Free API for [Bot Designer for Discord](https://botdesignerdiscord.com) (BDFD) developers**

Cards · Captcha · Transcripts · Quotes · Reminders — no API key, no signup.

[![Website](https://img.shields.io/badge/website-bdfdapi.xyz-5865F2?style=for-the-badge)](https://bdfdapi.xyz)
[![Docs](https://img.shields.io/badge/docs-read-2ea44f?style=for-the-badge)](https://bdfdapi.xyz/docs)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/2uhpTR6CZD)
[![Status](https://img.shields.io/badge/status-operational-brightgreen?style=for-the-badge)](https://bdfdapi.xyz/status)

![Welcome card](https://www.bdfdapi.xyz/api/welcome?username=BdfdAPI&message=Free%20API%20for%20BDFD%20developers&avatar=https://cdn.discordapp.com/embed/avatars/0.png&serverName=bdfdapi.xyz)

</div>

## 📊 Live stats

| Metric | Value |
|---|---|
| Total API requests served | **25,000+** |
| Endpoints | **9** |
| Most used | Welcome cards |
| Uptime / status | [bdfdapi.xyz/status](https://bdfdapi.xyz/status) |
| Live numbers (JSON) | [bdfdapi.xyz/api/stats](https://www.bdfdapi.xyz/api/stats) |

## ✨ Endpoints

| Endpoint | What it does | Docs |
|---|---|---|
| `GET /api/welcome` | Welcome / goodbye cards — 10 themes, custom backgrounds, status dot, tags | [docs](https://bdfdapi.xyz/docs/welcome) |
| `GET /api/rank` | Rank / level cards with glowing XP progress bar | [docs](https://bdfdapi.xyz/docs/rank) |
| `GET /api/leaderboard` | Leaderboard cards with medals and XP bars | [docs](https://bdfdapi.xyz/docs/leaderboard) |
| `GET /api/captcha` | Captcha images + banner images | [docs](https://bdfdapi.xyz/docs/captcha) |
| `POST /api/transcript` | Ticket / channel transcripts as a shareable web page | [docs](https://bdfdapi.xyz/docs/transcript) |
| `GET /api/quote` | Random quotes | [docs](https://bdfdapi.xyz/docs/quote) |
| `POST /api/remind` | Bot-token reminders — DM or channel, daily/weekly repeat | [docs](https://bdfdapi.xyz/docs/remind) |
| `GET /api/canvas/:id` | Your own designed images — layers + `{{placeholders}}`, drag-and-drop [builder](https://www.bdfdapi.xyz/canvas-builder), [gallery](https://www.bdfdapi.xyz/canvas-gallery) | [docs](https://bdfdapi.xyz/docs/canvas) |
| `GET /api/stats` | Live API status and usage | [status](https://bdfdapi.xyz/status) |

## 🖼️ Card previews

| Welcome | Rank |
|---|---|
| ![Welcome](https://www.bdfdapi.xyz/api/welcome?username=Cenzo&message=Welcome%20to%20Cenzo.org!&avatar=https://cdn.discordapp.com/embed/avatars/1.png&serverName=Cenzo.org) | ![Rank](https://www.bdfdapi.xyz/api/rank?username=Cenzo&avatar=https://cdn.discordapp.com/embed/avatars/1.png&level=12&currentXP=750&requiredXP=1000&rank=3) |

![Leaderboard](https://www.bdfdapi.xyz/api/leaderboard?title=Top%20Members&name1=Cenzo&xp1=9500&level1=12&name2=Alex&xp2=7200&level2=10&name3=Sam&xp3=5100&level3=8)

## 🚀 Quick start (BDFD)

Welcome card when a member joins — trigger `$onJoined`:

```
$image[https://www.bdfdapi.xyz/api/welcome?username=$username&avatar=$authorAvatar&message=Welcome%20to%20the%20server!&serverName=$serverName]
```

Rank card — trigger `!rank`:

```
$image[https://www.bdfdapi.xyz/api/rank?username=$username&avatar=$authorAvatar&level=5&currentXP=350&requiredXP=1000]
```

Reminder — trigger `!remind`:

```
$httpPost[https://www.bdfdapi.xyz/api/remind;{"botToken":"YOUR_BOT_TOKEN","authorID":"$authorID","message":"$message","minutes":60}]
```

More copy-paste commands in [`examples/`](examples/). Design cards visually with the [card builder](https://bdfdapi.xyz/builder), grab ready templates from [templates](https://bdfdapi.xyz/templates), or follow the [guide](https://bdfdapi.xyz/guide).

## 💡 Why BdfdAPI?

- **No API key** — every endpoint is open, rate limits are generous
- **Built for BDFD** — parameters and examples written for BDScript, not generic REST
- **Customisable** — themes, colours, custom background images, glow, layout options
- **Visual builder** — design in the browser, copy the URL, paste into BDFD
- **Secure by design** — SSRF protection, rate limiting, bot tokens deleted after reminder delivery
- **Free** — supported by ads and donations

## 🗺️ Roadmap

- [x] Welcome / rank / leaderboard cards v2
- [x] Captcha + banner images
- [x] Transcripts with expiry
- [x] Reminder API (repeat + channel delivery)
- [ ] Music API (in testing)
- [ ] More card types

## 🤝 Support & community

- 📖 Docs: https://bdfdapi.xyz/docs
- 💬 Discord: https://discord.gg/2uhpTR6CZD
- 📝 Changelog: https://bdfdapi.xyz/changelog
- ✉️ Email: cenzo.business@gmail.com

If BdfdAPI helps your bot, a ⭐ helps other BDFD developers find it.

---

<div align="center">

Made by [Cenzo](https://github.com/Cenzo-tz) · [bdfdapi.xyz](https://bdfdapi.xyz)

Not affiliated with Discord Inc. or Bot Designer for Discord.

</div>
