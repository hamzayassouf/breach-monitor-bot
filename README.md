# 🔐 Breach Monitor Bot

A Telegram bot that checks whether an email address has appeared in a **known data breach**, and offers paid continuous monitoring with an instant alert when a new breach appears.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?logo=telegram&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)

> 🇸🇾 Arabic documentation: [README.ar.md](README.ar.md)

---

## Why this project

Leaked credentials are one of the most common starting points for account takeover and phishing. Most people never find out their email was part of a breach. This bot makes the check as simple as sending a message, and explains in plain language what to do next. The replies are in Arabic, for users who are not served well by English-only tools.

## Features

### Free check (instant, no account)
1. The user sends `/start` and gets a short introduction.
2. The user sends an email address as a plain message.
3. The bot validates the format, then queries [XposedOrNot](https://xposedornot.com), a free public breach database.
4. The bot replies with the names of any breaches found, plus practical advice: change the password, enable 2FA, and stop reusing passwords.

### Paid monitoring (Telegram Stars)
| Plan | Price | Emails watched |
|---|---|---|
| Individual | 100 ⭐ / 30 days | 1 |
| Company | 500 ⭐ / 30 days | up to 10 |

- `/subscribe`: choose a plan and pay with **Telegram Stars**, Telegram's built-in payment system (no external merchant account needed)
- `/watch <email>` and `/unwatch <email>`: add or remove a watched address
- `/mystatus`: subscription status, expiry date and watched addresses
- **Daily re-check at 09:00 UTC**: every watched address is checked again and compared with the last stored result. If a *new* breach appears, the user gets an alert immediately.
- Renewing early extends the current period instead of restarting it, so no paid days are lost.
- Subscriptions do not auto-renew. When one expires, the user is notified once and monitoring stops.

### Data deletion (GDPR)
`/deletemydata` permanently erases the subscription and all watched addresses after a one-tap confirmation.

## Security & privacy by design

| Measure | Why it matters |
|---|---|
| **No storage on free checks.** The email is only sent to the lookup API. | Data minimisation: nothing is kept unless the user subscribes. |
| **Rate limiting.** One free check per chat every 15 seconds. | Protects the free upstream API from abuse and scripted mass lookups. |
| **Input validation.** Email format is checked before any lookup. | Rejects junk input early. |
| **Secrets in `.env`.** The bot token is never in the code, and `.env` is excluded by `.gitignore`. | Prevents credentials from leaking through the repository. |
| **Local DB excluded from git.** `subscriptions.db` is in `.gitignore`. | Personal data never ends up on GitHub. |
| **Right to erasure.** `/deletemydata` | GDPR compliance. |
| **Trusted public data source.** The bot uses XposedOrNot only. | The bot never handles stolen data directly. |

## Architecture

```
breach-monitor-bot/
├── bot.py            # Telegram layer: commands, payments, free check, daily job
├── breach_check.py   # Breach lookup (provider can be swapped without touching the bot)
├── db.py             # SQLite storage: subscriptions + watched emails
├── payments.py       # Plan catalogue and prices (Telegram Stars)
├── requirements.txt
└── .env.example      # Template for the bot token
```

The breach lookup is kept separate from the bot logic, so the data provider can later be swapped (for example to the paid HaveIBeenPwned API) by changing a single module.

## Run it locally

1. Create a bot with [@BotFather](https://t.me/BotFather) and copy its token.
2. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Create your `.env` file and put the token in it:
   ```bash
   cp .env.example .env
   ```
4. Start the bot:
   ```bash
   python bot.py
   ```
5. Open the bot in Telegram and send `/start`.

`subscriptions.db` is created automatically on first run.

## Known limitations & roadmap

- **Hosting:** the bot currently runs only while the local machine is on. For 24/7 operation it needs a server (Railway, Render or a VPS).
- **Database encryption:** `subscriptions.db` is not encrypted at rest. Before any real launch, disk and file permissions on the host must be hardened.
- **Pricing:** plan prices are placeholders until tested with real users.
- **Privacy policy:** a clear privacy policy is required before public launch, since the bot stores emails for subscribers.
- **Planned:** phishing link checks, a WhatsApp version, monthly reports and a subscriber dashboard.

## What I learned

- Building a Telegram bot with `python-telegram-bot`, including scheduled jobs and in-app payments
- Designing for **privacy and GDPR** from the start: data minimisation and the right to erasure
- Applying basic **abuse protection** (rate limiting, input validation) to a public-facing service
- Keeping secrets out of version control

---

**Author:** Hamza Yassouf · [Portfolio](https://hamzayassouf.github.io) · [GitHub](https://github.com/hamzayassouf)
