# Virlo List Top Videos API: pricing, parameters and code examples

`virlo/list-top-videos` · data API · Virlo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/virlo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=virlo%2Flist-top-videos#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Post-level discovery of top short-form videos across TikTok, YouTube Shorts and Instagram Reels; `viral_today` for what is trending right now.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=virlo%2Flist-top-videos#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=virlo%2Flist-top-videos#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "virlo/list-top-videos", "ranking": "most_viewed"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('virlo/list-top-videos', {'ranking': 'most_viewed'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("virlo/list-top-videos", {
  "ranking": "most_viewed"
});
console.log(result.output ?? result.outputs ?? result);
```

**Go** · [Set up the Go module](../../../sdk/go) and save as `main.go`. Run with `go run .`.

```go
package main

import (
	"context"
	"encoding/json"
	"log"
	"os"
	"time"

	sandbase "github.com/sandbaseai/sandbase/sdk/go"
)

func main() {
	c, err := sandbase.NewClient("")
	if err != nil {
		log.Fatal(err)
	}
	ctx, cancel := context.WithTimeout(context.Background(), 15*time.Minute)
	defer cancel()
	result, err := c.Run(ctx, "virlo/list-top-videos", sandbase.Params{
		"ranking": "most_viewed",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/virlo/list-top-videos` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum rows to return after filtering (1-100).  |
| `ranking` | string | yes | `most_viewed` (all-time top by views), `most_liked` (top by likes) or `viral_today` (top-99 of the day with `virality_score`).  |
| `platform` | string |  | Keep only posts from this platform (filtered client-side over the full ranking).  |

## Details

This API returns leaderboards of top-performing short-form videos across TikTok, YouTube Shorts, and Instagram Reels, including view, like, comment, and share counts. It accepts a ranking type (`most_viewed`, `most_liked`, or `viral_today`), an optional platform filter, and a result limit. Returned engagement metrics represent current values rather than historical snapshots.

### Use cases

- Monitor today's trending short-form videos by querying the `viral_today` ranking.
- Identify all-time high-reach content across specific platforms like TikTok or Instagram Reels.
- Benchmark video engagement rates and share-to-view ratios within specific creator niches.
- Discover top-performing content creators to evaluate for influencer marketing campaigns.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/virlo/list-top-videos" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ranking": "most_viewed"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum rows to return after filtering (1-100). |
| `platform` | string | No | Keep only posts from this platform (filtered client-side over the full ranking). |
| `ranking` | string | Yes | `most_viewed` (all-time top by views), `most_liked` (top by likes) or `viral_today` (top-99 of the day with `virality_score`). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "generated_at": null,
  "observed_at_ms": 1798437069211,
  "platform": null,
  "ranking": "most_viewed",
  "source_url": "https://virlo.ai/api/data/most-viewed-videos",
  "total": 200,
  "videos": [
    {
      "author": {
        "avatar_url": "https://images.weserv.nl/?url=https%3A%2F%2Fmedia.virlo.ai%2Favatars%2F5dfc37ec1a1747d6e8bd84804a114a1559952c930df48de3a85a78a079a91236.heic&output=jpg&w=160...",
        "followers": 233931,
        "id": "cac7d6c4-6612-4a17-800c-fbbc147b07c9",
        "nickname": "rachel🧸",
        "username": "rachelfelianaa",
        "verified": false
      },
      "comments": 26237,
      "description": "Hampiiiir😭 #game #ipadgames ",
      "engagement_rate": 0.63,
      "id": "9b217ded-3724-46ea-b7e2-6e3161a630e1",
      "likes": 4769239,
      "niche": "gaming",
      "platform": "tiktok",
      "publish_date": "2024-06-15T11:19:15",
      "shares": 440656,
      "thumbnail_url": "https://haqjqurmoxbbctfutwhr.supabase.co/storage/v1/object/public/thumbnails/ecb383a1-e97f-45ee-85f3-5f0b73d47068.jpg",
      "url": "https://www.tiktok.com/@rachelfelianaa/video/7380688056170482949",
      "views": 829616540,
      "virality_score": null
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `videos[].id` | Unique UUID assigned to the video record. |
| `videos[].url` | Direct canonical URL to the video on its native platform. |
| `videos[].platform` | Source social media platform of the video, such as `tiktok`. |
| `videos[].publish_date` | Publication timestamp in ISO 8601 format (YYYY-MM-DDTHH:MM:SS). |
| `videos[].views` | Current total view count for the video. |
| `videos[].likes` | Current total like count for the video. |
| `videos[].engagement_rate` | Engagement rate expressed as a percentage value. |
| `videos[].virality_score` | Virality rating score, populated for the `viral_today` ranking and null for all-time rankings. |
| `videos[].author.username` | Account handle of the creator who published the video. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the data was retrieved. |

### Notes

- The `ranking` parameter accepts `most_viewed` (all-time views), `most_liked` (all-time likes), or `viral_today` (daily top 99 ranked with a virality score).
- The `limit` parameter controls the number of returned records up to a maximum of 100, while the `platform` filter operates client-side on the retrieved list.
- To analyze creator-level standings rather than individual video posts, use the [virlo/creator-leaderboard](creator-leaderboard.md) API.
- Data comes from Virlo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/virlo/list-top-videos.json`](../../../catalog/models/virlo/list-top-videos.json) · Store page: https://www.sandbase.ai/model/virlo/list-top-videos
