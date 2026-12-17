# TikTok + YouTube Creator List (n8n + InsightSocial)

Type a topic and this workflow builds a list of TikTok creators and YouTube channels who post
about it, inside the follower range you want, with the public business email each one has
published. Every creator becomes one row in Google Sheets (also handed over as a CSV file): handle,
followers, country, email, where the email was found, and a confidence score.

One run with the default settings costs **about 270 credits**, plus **250 for each YouTube email
lookup that finds an address** (up to 3 by default). Lookups that find nothing are free. We
measured it on 2026-12-14; the breakdown is under [Cost](#cost).

## What you get

A run of this exact workflow on 2026-12-14 (keyword `meal prep`, markets `US,GB,CA,AU`, the other
settings at their defaults) is in
[`samples/rows-meal-prep-2026-12-14.json`](samples/rows-meal-prep-2026-12-14.json). It returned 22
creators, 9 of them with an email: 7 of 12 TikTok creators and 2 of 10 YouTube channels. The email
addresses are masked in the sample; your run shows them in full.

| platform | handle | followers | country | email | email_found_in |
|---|---|---|---|---|---|
| TikTok | sundaymealprep | 6,812 | US | j***@sundaymealprep.com | link_in_bio |
| TikTok | chrismertz.fit | 227,759 | AU | c***@gmail.com | bio |
| YouTube | barefoodtim | 1,290,000 | US | t***@timlaielli.com | email button |

## How it works

1. **Your topic.** Set it once in the `Your niche` node, with the follower range and how many
   creators to look up on each platform.
2. **Find creators.** One search on each platform with one InsightSocial key: TikTok's account
   search and YouTube's channel search for your keyword. Only accounts inside your follower range go
   on.
3. **TikTok emails.** For each TikTok creator, the profile call reads the bio and follows the bio
   link (Linktree, Beacons, their own site) to find a contact email. It labels each email `own` or
   `management` and gives it a confidence score from 0 to 1.
4. **YouTube emails.** The channel call reads each channel's About text. Most YouTubers keep their
   email behind the **View email address** button instead, so the biggest channels still without
   an email get that lookup, up to `youtube_email_lookups` of them.
5. **Deliver.** Rows with an email come first. They are appended to your Google Sheet and also
   returned as a CSV file you can download from the last node.

## Cost

Credits are per call and per endpoint. Failed calls and empty results cost nothing.

| Call | Credits |
|---|---|
| TikTok account search (`/v1/tiktok/search/users`) | 10 |
| YouTube channel search (`/v1/youtube/search`, `type=channels`) | 10 |
| Each TikTok profile with contacts (`/v1/tiktok/profile`, `include=contacts`) | 10 to 20 |
| Each YouTube channel (`/v1/youtube/channel`) | 10 |
| Each YouTube email button lookup (`/v1/youtube/channel/about`) that finds an address | 250 |
| **One run: 15 TikTok + 10 YouTube, no email lookups** | **about 270** |
| One run with 3 email lookups that all find an address | about 1,020 |

In the measured run, every TikTok profile cost 10 credits, and one of the three email lookups found
nothing, so it was free. If someone made the same call recently, the shared cache
answers it for less. Pro includes 10,000 API credits a month; the free plan's 500 covers one run. On
the free plan, set `youtube_email_lookups` to 0. If you leave it on, those calls fail without a
charge and the run still finishes. Plans are at
[insightsocial.app/pricing](https://www.insightsocial.app/pricing).

## Setup

1. **Import** [`tiktok-youtube-creator-list.workflow.json`](tiktok-youtube-creator-list.workflow.json)
   into n8n (Workflows > Import from File).
2. **InsightSocial key.** Get a key at
   [insightsocial.app/portal/api/keys](https://www.insightsocial.app/portal/api/keys). The free
   plan works. In n8n, create a **Header Auth** credential named `InsightSocial API`: set Name to
   `x-api-key` and Value to your key. Select it on the six HTTP nodes.
3. **Google Sheets.** Connect it. In `Log to Google Sheets`, pick a spreadsheet whose first row is
   `date, platform, handle, name, url, followers, country, email, email_found_in, email_role,
   email_confidence, other_emails, website, bio`. If you only want the CSV, delete that node.
4. **Your topic.** Edit `Your niche` and click **Execute workflow**.

| Setting | Example | What it does |
|---|---|---|
| `keyword` | meal prep | The topic searched on both platforms |
| `min_followers` / `max_followers` | 5000 / 2000000 | Keeps creators inside this range |
| `markets` | US,GB,CA,AU | Keeps creators registered in these countries; blank keeps all |
| `tiktok_creators` | 15 | How many TikTok creators to look up |
| `youtube_creators` | 10 | How many YouTube channels to look up |
| `youtube_email_lookups` | 3 | How many channels get the email button lookup, 0 to skip |

## Swap in anything

The HTTP nodes call plain REST endpoints that all return the same JSON envelope. Some ideas:

- `/v1/tiktok/search/hashtag` or `/v1/tiktok/search/top` to find creators through their videos
  instead of their account names
- `/v1/tiktok/similar` to grow the list from one creator you already like
- `/v1/youtube/search` with `type=shorts` to find channels that post Shorts on your topic

The full list is at
[`api.insightsocial.app/v1/endpoints`](https://api.insightsocial.app/v1/endpoints), which is free
and needs no key. It shows every path, parameter and price. Docs:
[insightsocial.app/docs](https://www.insightsocial.app/docs).

## Honest caveats

- About half the creators in a run have no public email. The rest of their row (handle, followers,
  country, bio, website) is still useful for a DM.
- TikTok's account search matches names and bios, so it favours accounts with your keyword in their
  name. Swap in the hashtag search for creators who post about the topic under any name.
- The country filter runs after the profile calls, so creators outside your markets are still
  charged. A YouTube channel with no country listed is kept.
- An email found on a linked website can belong to a brand the creator works with. Check
  `email_role` and `email_confidence` before you send anything, and send only what you would want
  to receive.
- Follow the anti-spam law where you and they live (CAN-SPAM, GDPR, CASL): say who you are and give
  an easy way to opt out.

## More workflows

- [n8n-tiktok-youtube-trend-radar](https://github.com/insightsocial/n8n-tiktok-youtube-trend-radar):
  every weekday, this week's top TikToks and YouTube Shorts in your niche, with a brief on why they
  spread.
- [n8n-nodes-insightsocial](https://github.com/insightsocial/n8n-nodes-insightsocial): the
  InsightSocial community node.

## License

MIT
