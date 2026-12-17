# Oncology cards to Telegram

The twice-daily oncology card goes from here to the public channel @OncoDoc_Academy through a Telegram bot.

## One-time setup (done by the owner)
1. In Telegram, @BotFather → /newbot → copy the token.
2. Add the bot to @OncoDoc_Academy as an administrator with the right to post messages (done 17 Dec 2026).
3. In this repository: Settings → Secrets and variables → Actions → New repository secret, name `TELEGRAM_BOT_TOKEN`, value the token. Do not paste the token anywhere else.

## How a card is posted
1. An entry is added to `posts.json` with `id`, `caption`, `image` (a file in this repository, e.g. `cards/card.png`) or `image_url`, and `posted: false`.
2. GitHub Actions runs at 05:00 and 17:00 UTC (08:00 and 20:00 Riyadh). It takes the first entry that is not posted, sends the PNG and caption to the channel with sendPhoto, and marks the entry posted with the Telegram message id.
3. Manual run: Actions → post-card → Run workflow.

## Files
- `.github/workflows/post-card.yml` — schedule and permissions
- `.github/scripts/post_next.py` — the posting script (standard library only)
- `posts.json` — the queue
- `cards/` — the card images
