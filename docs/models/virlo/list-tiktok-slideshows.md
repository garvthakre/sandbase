# Virlo List Tiktok Slideshows API: pricing, parameters and code examples

`virlo/list-tiktok-slideshows` · data API · Virlo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/virlo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=virlo%2Flist-tiktok-slideshows#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discovery of high-performing TikTok photo slideshows by region, category, format or hook type, with pagination.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=virlo%2Flist-tiktok-slideshows#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=virlo%2Flist-tiktok-slideshows#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "virlo/list-tiktok-slideshows"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('virlo/list-tiktok-slideshows', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("virlo/list-tiktok-slideshows", {});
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
	result, err := c.Run(ctx, "virlo/list-tiktok-slideshows", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/virlo/list-tiktok-slideshows` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows per page (1-100).  |
| `offset` | number |  | Zero-based row offset; pass `next_offset` from the previous page to continue.  |
| `region` | string |  | Two-letter region code (e.g. `US`, `GB`); see `filters.region`. Pattern: ^[A-Za-z]{2}$.  |
| `category` | string |  | Category slug, e.g. `beauty`, `tech`; see `filters.category`.  |
| `hook_type` | string |  | Hook-type label, e.g. `question`, `bold_claim`; see `filters.hook_type`.  |
| `view_bucket` | string |  | View bucket label, e.g. `100M+`, `50M-100M`, `10M-50M`; see `filters.view_bucket`.  |
| `content_format` | string |  | Content-format label, e.g. `storytime`, `listicle`; see `filters.content_format`.  |

## Details

Returns a catalog of high-performing TikTok photo slideshow posts that have accumulated over 10 million views, along with engagement metrics, creator details, and taxonomy labels. The endpoint accepts optional parameters to filter by region, category, content format, hook type, and view bucket count. Pagination is managed via row limit and offset parameters.

### Use cases

- Identify top-performing slideshow hook formulas and text overlays across specific content categories.
- Benchmark engagement rates including likes, bookmarks, and shares for multi-image TikTok posts.
- Filter high-view photo posts by country code to evaluate regional content trends.
- Analyze the optimal image count and formatting styles used in viral photo carousels.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/virlo/list-tiktok-slideshows" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Category slug, e.g. `beauty`, `tech`; see `filters.category`. |
| `content_format` | string | No | Content-format label, e.g. `storytime`, `listicle`; see `filters.content_format`. |
| `hook_type` | string | No | Hook-type label, e.g. `question`, `bold_claim`; see `filters.hook_type`. |
| `limit` | number | No | Rows per page (1-100). |
| `offset` | number | No | Zero-based row offset; pass `next_offset` from the previous page to continue. |
| `region` | string | No | Two-letter region code (e.g. `US`, `GB`); see `filters.region`. Pattern: ^[A-Za-z]{2}$. |
| `view_bucket` | string | No | View bucket label, e.g. `100M+`, `50M-100M`, `10M-50M`; see `filters.view_bucket`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "filters": {
    "category": [
      {
        "count": 152,
        "value": "entertainment"
      }
    ],
    "content_format": [
      {
        "count": 132,
        "value": "listicle"
      }
    ],
    "hook_type": [
      {
        "count": 103,
        "value": "none"
      }
    ],
    "region": [
      {
        "count": 308,
        "value": "US"
      }
    ],
    "view_bucket": [
      {
        "count": 63,
        "value": "100M+"
      }
    ]
  },
  "next_offset": 20,
  "observed_at_ms": 1798437068685,
  "query": {
    "category": null,
    "content_format": null,
    "hook_type": null,
    "limit": 20,
    "offset": 0,
    "region": null,
    "view_bucket": null
  },
  "slideshows": [
    {
      "author": {
        "avatar_url": "https://images.weserv.nl/?url=https%3A%2F%2Fmedia.virlo.ai%2Favatars%2F52f54f9c30362359570c3a08e3ae787f42998ae40d8c583f2fe58cd27bdcaab4.heic&output=jpg&w=160...",
        "followers": 449255,
        "nickname": "Erin Confortini",
        "username": "itserinconfortini",
        "verified": false
      },
      "bookmarks": 83256,
      "category": "home_garden",
      "comments": 7848,
      "content_format": "tutorial",
      "description": "Designing a home is SO much easier when you can actually visualize the space before spending the money 🤍 One of my favorite ways I’ve been using @ChatGPT lat...",
      "hashtags": [
        "chatgpt_partner"
      ],
      "hook_text": "how i used chatgpt to\ndesign and decorate to\nmy new home",
      "hook_type": "tutorial_promise",
      "id": "c8241e87-e13c-4fd7-bbc1-c62f9126ce7f",
      "image_count": 10,
      "likes": 298934,
      "primary_topic": "Using ChatGPT for home interior design",
      "publish_date": "2026-06-17T22:29:27+00:00",
      "region": "US",
      "shares": 19500,
      "thumbnail_url": "https://haqjqurmoxbbctfutwhr.supabase.co/storage/v1/object/public/thumbnails/ebaa347a775959ed35ca1509c500fd710af7a88a91a3098e6bbec9042060cfa8.webp",
      "url": "https://www.tiktok.com/@itserinconfortini/photo/7652495044515007775",
      "views": 593968887
    }
  ],
  "source_url": "https://virlo.ai/api/data/tiktok-slideshows?limit=20&offset=0",
  "total": 1000
}
```

### Response fields

| Field | Meaning |
|---|---|
| `slideshows[].id` | Unique UUID identifier assigned to the slideshow record. |
| `slideshows[].url` | Canonical URL pointing directly to the photo post on TikTok. |
| `slideshows[].views` | Total count of observed video and photo views on the post. |
| `slideshows[].hook_text` | Text overlay extracted from the initial slide used as the visual hook. |
| `slideshows[].hook_type` | Categorical hook label applied to the opening slide, such as tutorial_promise or bold_claim. |
| `slideshows[].image_count` | Total number of still images contained in the slideshow. |
| `slideshows[].author.username` | TikTok handle of the post creator without the leading at symbol. |
| `filters` | Aggregated facet vocabularies and occurrence counts for categories, formats, hook types, regions, and view buckets across the dataset. |
| `next_offset` | Integer offset value to supply in subsequent requests to fetch the next page of results. |

### Notes

- Supports pagination using `limit` (between 1 and 100) and `offset`; pass `next_offset` from the response to fetch successive pages.
- Filter parameters such as `category`, `hook_type`, and `region` must match existing values in the `filters` facet lists, or they evaluate to not found.
- The `region` parameter strictly requires a two-letter ISO country code format like `US` or `GB`.
- For video-specific viral content and opening text strategies, see [virlo/list-viral-hooks](list-viral-hooks.md) and [virlo/list-top-videos](list-top-videos.md).
- Data comes from Virlo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/virlo/list-tiktok-slideshows.json`](../../../catalog/models/virlo/list-tiktok-slideshows.json) · Store page: https://www.sandbase.ai/model/virlo/list-tiktok-slideshows
