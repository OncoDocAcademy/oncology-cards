# Oncology cards to Telegram

OncoDoc Academy's public channel @OncoDoc_Academy is posted through a Telegram bot and this repository's queues.

## One-time setup (done by the owner)
1. In Telegram, @BotFather -> /newbot -> copy the token.
2. Add the bot to @OncoDoc_Academy as an administrator with permission to post messages (done 17 Dec 2026).
3. In this repository: Settings -> Secrets and variables -> Actions -> New repository secret, name `TELEGRAM_BOT_TOKEN`, value the token. Do not paste the token anywhere else.

## Schedule (Riyadh time)
- Cards post four times a day: 04:15, 10:15, 16:15 and 22:15 (`post-card.yml`; UTC cron `15 1,7,13,19 * * *`).
- Videos post four times a day: 01:15, 07:15, 13:15 and 19:15 (`post-video.yml`), three hours off the card slots so a late GitHub run cannot collide with a card.

## Writers (each appends to the END of its queue; append-only, never reorder or delete)
- `posts.json` — cards. Four a day in total: Oncology infographic builds at 00:00 and 12:00 (2), the Oncology Updates job at 09:30 (1), and the Oncology discovery feed at 11:00 (1, source `discovery`). A Muse card may be added only when fewer than 4 unposted cards wait.
- `video-posts.json` — videos (Muse): vertical 9:16 MP4, 2-3 minutes, caption at most 1024 characters, exactly one of `video` or `video_url`.

## How a card is posted
1. An entry is appended to `posts.json` with `id`, `caption`, `image` (a file in this repo, e.g. `cards/card.png`) or `image_url`, and `posted: false`.
2. GitHub Actions runs at the card slots, takes the first entry not yet posted, sends the PNG and caption to the channel with sendPhoto, and marks the entry posted with the Telegram message id.
3. Manual run: Actions -> post-card -> Run workflow.

## Caption rules
- Every caption ends with the standard links footer below, appended verbatim as the last lines after a blank line: the footer is part of the caption, not prose. Copy it character for character; do not reword, reorder, shorten or drop a link.
- Maximum 1024 characters for cards and videos (Telegram's caption limit). `.github/scripts/validate_queues.py` refuses any queue entry over 1024, and `post_next_video.py` exits without posting an over-long video caption; the card poster sends whatever the validator let through and Telegram refuses anything over its limit. Nothing truncates a caption.
- The footer is 424 characters (426 with the blank line before it), so the takeaways, source and questions must fit in about 598 characters.

```
Follow OncoDoc:
Telegram: https://t.me/OncoDoc_Academy · https://t.me/VTE_PROPHYLAXIS · https://t.me/Jobs_adds
WhatsApp: https://whatsapp.com/channel/0029Vb96eYy90x2uva4hAB37 · https://whatsapp.com/channel/0029Vb9zzDzGE56uGMzBiW29
Instagram: https://www.instagram.com/oncodocacademy/ · https://www.instagram.com/notice_it_early/
Facebook: https://www.facebook.com/1520984031100125 · https://www.facebook.com/1491948057335710
```

Every caption ends with the standard links footer (the block above); keep the whole caption within the platform limit — if it exceeds 1024 characters, shorten the prose, never the footer.

## Files
- `.github/workflows/post-card.yml` — card schedule and permissions
- `.github/workflows/post-video.yml` — video schedule
- `.github/workflows/validate-queues.yml` — append-only and entry-shape checks
- `.github/scripts/post_next.py`, `post_next_video.py`, `validate_queues.py`, `verify_refs.py` — posting and checks
- `posts.json` — card queue; `video-posts.json` — video queue
- `cards/` and `videos/` — media files
- `card-style.md` — oncology card house style, version 2 (mobile book, 1440 px); `template.md` — fill-in template and caption footer
