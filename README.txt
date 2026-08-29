# Telegram Facebook UID Status Monitor

## Main behavior
- Recovery and Deletion monitors are separate.
- Playwright checks the rendered Facebook profile page every 5 minutes.
- The scheduled checker is SILENT when nothing changed.
- A Telegram notification is sent only when the detected status changes, e.g. UNKNOWN -> LIVE or LIVE -> DEAD.
- `/scan` is also silent when there are no status changes.
- `/addrecovery` and `/adddeletion` perform an immediate first check.

## UID information
Each monitored UID can store:
- Issue / case name
- Amount
- Owner
- Details / notes
- Last detected status
- Last checked time
- Facebook rendered-text marker
- HTTP status

Use:
`/setinfo recovery UID | Issue | Amount | Owner | Details`

Example:
`/setinfo recovery 100070780590181 | Codilla Suspended Acc | 2500 | Karl | Recovery case; check appeal status`

## Commands
- `/addrecovery 123456789`
- `/adddeletion 123456789`
- `/setinfo recovery UID | Issue | Amount | Owner | Details`
- `/setinfo deletion UID | Issue | Amount | Owner | Details`
- `/scan`
- `/list`
- `/remove recovery UID`
- `/remove deletion UID`
- `/help`

Each UID result includes inline buttons for Update Info, List of UIDs, Delete UID, and Open Profile.

## Detection note
The detector uses the rendered Facebook page text and common unavailable-page markers. LIVE/DEAD is a signal and is not a guaranteed determination of whether Facebook has disabled, suspended, locked, restricted, or restored an account.

## Security
BOT_TOKEN is a credential. If the token has been shared publicly, regenerate it with BotFather and replace it in config.py.

## Render deployment (Telegram-only)
This project is configured as a Render Background Worker, not a Web Service. It does not need an HTTP port because Telegram long polling is the interface.

1. Create a new Render service from this repository and choose the Background Worker/worker defined by render.yaml.
2. Set environment variables BOT_TOKEN and ALLOWED_CHAT_ID in Render.
3. Deploy. The Docker image already contains Chromium for Playwright.
4. The worker keeps Telegram polling and the 5-minute scheduler running. If the process crashes, Render can restart the worker according to the service restart policy/plan.

Important: the bot itself is Telegram-only, but Render is the hosting platform. Persistent UID data across a full redeploy/recreation requires a persistent disk or an external database; the included JSON file persists only while the worker filesystem persists.
