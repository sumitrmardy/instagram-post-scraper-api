# Instagram Post Scraper - Likes, Comments & Views

> **This repository holds usage examples only.** The scraper itself runs on Apify:
> **[https://apify.com/sumitr_mardy/instagram-post-scraper](https://apify.com/sumitr_mardy/instagram-post-scraper)** (no install, no server, pay per result).
>
> Examples here: [Python](examples/run.py) · [Node.js](examples/run.mjs) · [cURL](examples/run.sh) · [input.json](examples/input.json)

Paste Instagram post and reel links and get one row per post: likes, comments, views, caption, hashtags, mentions, posting date, image and video URLs, carousel items, reel audio and the author's follower count. Built for influencer campaign reports, engagement tracking and content research.

**$0.50 per 1,000 posts.** Deleted posts and invalid lines are returned free. No Instagram login, no cookies.

## What you get

| Field | Example |
|---|---|
| `type` | `reel`, `video`, `image` or `carousel` |
| `likes`, `comments`, `views` | 50800, 342, 440295 |
| `caption`, `hashtags`, `mentions` | "2026 mindset ...", ["growth"], ["someone"] |
| `postedAt` | 2025-12-30T13:25:27Z |
| `ownerUsername`, `ownerFullName`, `ownerVerified` | jayshetty, Jay Shetty, true |
| `ownerFollowers`, `ownerPosts` | 18917934, 4200 |
| `displayUrl`, `videoUrl`, `carouselItems` | media links (Instagram links expire after some days) |
| `videoDurationSeconds`, `width`, `height` | 29.6, 1080, 1920 |
| `musicSong`, `musicArtist`, `musicOriginalAudio` | reel audio |
| `altText` | Instagram's accessibility text |
| `detailLevel` | `full` or `basic` (see limits) |
| `status` | `ok`, `not_found`, `failed`, `invalid_input`, `cost_limit_reached` |
| `input`, `shortcode`, `id`, `url`, `scrapedAt` | the line you gave, ids, canonical link, lookup time |

One row per input line, fixed shape: numbers always numbers, lists always lists, text always text. `status` says why a row is empty.

## How to use it

Put one post per line. All of these work:

```
https://www.instagram.com/reel/DS46KJNjva9/
https://www.instagram.com/p/C2dRyXas5NP/
https://www.instagram.com/natgeo/p/DFjfeKYNiHg/
C2dRyXas5NP
```

Duplicates are looked up and billed once. Schedule the same list daily to track how a campaign's numbers grow; every row carries `scrapedAt`.

## Pricing

Pay per event, **$0.0005 per post found** ($0.50 per 1,000), cheaper on higher Apify plans. `not_found`, `failed` and `invalid_input` rows are free. Apify adds its standard tiny start event per run.

## Status, measured

| | |
|---|---|
| Reels | 25 of 25 found in a 28-line test (the other lines were a duplicate, a deleted post and an invalid line) |
| Images and carousels | 18 of 19 found; the 19th was deleted |
| Access | plain requests from Apify's servers, no proxy, no login |

## Honest limits

- **You bring the links.** This Actor reads posts you list; it does not crawl profiles or hashtags.
- **Single-image posts come back at `detailLevel: basic`:** likes, caption, hashtags, date, image and author handle, but no follower count, and `comments` only when Instagram shows the count (otherwise `0`). Reels, videos and carousels are `full`.
- No comment text and no story or highlight data.
- Public posts only. Use the data in line with Instagram's terms and the privacy laws that apply to you.


<!-- seo:start -->
## What can you do with Instagram posts data?

- Measure likes, comments and views of campaign posts
- Collect captions and hashtags for content research
- Track reel performance for creators

## How to scrape Instagram posts

1. Open the actor and click **Try for free** (an Apify account is free, no card needed).
2. Fill in **Instagram post or reel URLs**.
3. Click **Start** and wait for the run to finish.
4. Download the results as JSON, CSV, Excel or HTML, or get them through the API, Zapier, Make, n8n or MCP.

## How much does it cost to scrape Instagram posts?

It costs **$0.50 per 1,000 posts** on the free plan, less on paid Apify plans, and failed inputs cost nothing. Apify's free plan includes $5 of monthly credit, which covers about **10,000 posts** every month.

## Is it legal to scrape Instagram posts?

This actor only reads publicly available data and does not log in. Scraping public data is generally lawful, but results can include personal data protected by GDPR, CCPA and similar laws, and each website has its own terms. Use the data for legitimate purposes and ask a lawyer if you are unsure.

## Related scrapers

- [Instagram Profile Scraper](https://apify.com/sumitr_mardy/instagram-profile-scraper)
- [Instagram Reels Transcript](https://apify.com/sumitr_mardy/instagram-reels-transcript)

<!-- seo:end -->

## Use it from AI agents (MCP)

Hosted, with OAuth sign-in (Claude, Cursor, VS Code and others):

```json
{
    "mcpServers": {
        "instagram-posts": {
            "url": "https://mcp.apify.com/?tools=sumitr_mardy/instagram-post-scraper"
        }
    }
}
```

With an API token instead of OAuth:

```json
{
    "mcpServers": {
        "instagram-posts": {
            "url": "https://mcp.apify.com/?tools=sumitr_mardy/instagram-post-scraper",
            "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
        }
    }
}
```

Local stdio:

```json
{
    "mcpServers": {
        "instagram-posts": {
            "command": "npx",
            "args": ["-y", "@apify/actors-mcp-server", "--actors", "sumitr_mardy/instagram-post-scraper"],
            "env": { "APIFY_TOKEN": "YOUR_APIFY_TOKEN" }
        }
    }
}
```

## Run it from code

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("sumitr_mardy/instagram-post-scraper").call(run_input={
    "postUrls": ["https://www.instagram.com/reel/DS46KJNjva9/", "C2dRyXas5NP"],
})
for p in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(p["ownerUsername"], p["type"], p["likes"], p["comments"], p["views"])
```

cURL (waits for the run and returns the rows):

```bash
curl -X POST "https://api.apify.com/v2/acts/sumitr_mardy~instagram-post-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"postUrls":["https://www.instagram.com/reel/DS46KJNjva9/"]}'
```

## Node.js

```js
import { ApifyClient } from "apify-client";

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor("sumitr_mardy/instagram-post-scraper").call({
  "postUrls": [
    "https://www.instagram.com/reel/DS46KJNjva9/",
    "https://www.instagram.com/reel/DULBkEngpxg/"
  ]
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

## FAQ

**Where does the posting date come from?** Instagram media ids encode their creation time to the millisecond; `postedAt` is read from the id.

**Do I need an Instagram account?** No.

**Why is a row `not_found`?** The post was deleted, archived or made private. Those rows are free.
