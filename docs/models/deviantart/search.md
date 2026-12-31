# DeviantArt Deviation Search API: pricing, parameters and code examples

`deviantart/search` · data API · DeviantArt · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/deviantart.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=deviantart%2Fsearch#inspect)

**Price:** $0.002084–$0.008336 per run in these examples (actual price may fall outside this range) · **Modes:** sync

Search artwork on DeviantArt by keywords and optional medium categories. Returns matching deviation items with image links, artist details, and post dates.

## Pricing

- Depends on parameters (`params.limit`).

| parameters | USD |
|---|---|
| limit=1 | 0.002084 |
| limit=30 | 0.002084 |
| limit=100 | 0.008336 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.002084 * Math.ceil(Math.min(100.0, Math.max(1.0, (params.limit ?? 30) * 1.0)) / 30.0))`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=deviantart%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=deviantart%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "deviantart/search", "keyword": "landscape illustration"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('deviantart/search', {'keyword': 'landscape illustration'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("deviantart/search", {
  "keyword": "landscape illustration"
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
	result, err := c.Run(ctx, "deviantart/search", sandbase.Params{
		"keyword": "landscape illustration",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/deviantart/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | integer |  | Rows to return, 1 to 100 (default 30). Billed per block of 30 rows. default `30`; range 1–100 |
| `keyword` | string | yes | Specifies the subject search query for DeviantArt artwork discovery, such as landscape. Queries artwork titles and metadata rather than performing exact username searches; use gallery with username to fetch work by a…  |
| `category` | string |  | Filters artwork discovery across actions using any_category, digital_art, traditional_art, photography, fan_art, literature, film_animation, or designs. Applies strictly to individual deviation items and does not…  |
| `page_token` | string |  | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page counts as one call, however many rows it holds. A…  |

## Details

This endpoint queries DeviantArt deviations matching a text query and optional category filter. It returns artwork records containing titles, descriptions, image asset URLs, and creator profiles. Results can be paged using cursor tokens.

### Use cases

- Discover art assets and landscape concepts matching specific thematic queries.
- Track newly posted deviations across creative categories like digital art or photography.
- Extract direct image and thumbnail URLs for automated mood boards or reference galleries.
- Collect artist profiles and deviation metadata based on topic searches.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/deviantart/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "landscape illustration"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | Specifies the subject search query for DeviantArt artwork discovery, such as landscape. Queries artwork titles and metadata rather than performing exact username searches; use gallery with username to fetch work by a specific creator. |
| `category` | string | No | Filters artwork discovery across actions using any_category, digital_art, traditional_art, photography, fan_art, literature, film_animation, or designs. Applies strictly to individual deviation items and does not guarantee complete portfolio representation for a creator. |
| `page_token` | string | No | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page counts as one call, however many rows it holds. A token is valid for 24 hours; the last page has no next_page_token. |
| `limit` | integer | No | Rows to return, 1 to 100 (default 30). Billed per block of 30 rows. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "search",
  "count": 30,
  "next_page_token": "pt1.8b615QIm8eP36WMmjwRdi9hMmsAyjeDt1rRs_n5QT5dLwrQEH4QYVQrZX2vyvappOm2Y7-hgM2l7t67hUySf4OChhehGd0eUcV0cZk68TV2o3iaORmVxwPxF2xUNyejKZuE0-Gknpe9yQ4Ru1UltS-Wnj...",
  "pagination": {
    "has_more": true,
    "page": 1,
    "stop_reason": null
  },
  "platform": "deviantart",
  "results": [
    {
      "author_avatar_url": "https://a.deviantart.net/avatars/n/i/nicknamejeffreyjiang.png?4",
      "author_name": "nicknamejeffreyjiang",
      "author_url": "https://www.deviantart.com/nicknamejeffreyjiang",
      "author_username": "nicknamejeffreyjiang",
      "id": "1426461350",
      "image_url": "https://images-wixmp-ed30a86b8c4ca887773594c2.wixmp.com/u/5237e797-4a93-4bff-a339-3bd118dc3794/u24s4h.jpg/v1/fill/w_1364,h_586,q_70,strp/valley_path_to_mount...",
      "platform": "deviantart",
      "posted_at": "2026-12-27T04:16:00.000Z",
      "text": "Want more AI art and wallpapers? Watch for new inspiration every day: https://www.deviantart.com/nicknamejeffreyjiang This artwork is available as a wide-scr...",
      "thumbnail_url": "https://images-wixmp-ed30a86b8c4ca887773594c2.wixmp.com/u/5237e797-4a93-4bff-a339-3bd118dc3794/u24s4h.jpg/v1/fit/w_300,h_825,q_70,strp/valley_path_to_mountai...",
      "title": "Valley Path to Mountain Town",
      "url": "https://www.deviantart.com/nicknamejeffreyjiang/art/Valley-Path-to-Mountain-Town-1426461350"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `next_page_token` | Cursor string passed to the next request to retrieve the following page of results. |
| `pagination.has_more` | Boolean indicator that signals whether additional pages of deviations are available. |
| `results[].id` | Unique numeric identifier for the deviation. |
| `results[].title` | Title assigned to the deviation by the creator. |
| `results[].url` | Web address for the deviation post on DeviantArt. |
| `results[].author_username` | DeviantArt handle of the user who submitted the artwork. |
| `results[].image_url` | Direct URL to the main deviation image file. |
| `results[].thumbnail_url` | Direct URL to a resized preview thumbnail image. |
| `results[].posted_at` | Timestamp indicating when the deviation was submitted, formatted in ISO 8601 UTC. |

### Notes

- The limit parameter accepts values from 1 to 100, with a default of 30 results per page.
- Pagination tokens expire after 24 hours and must be passed with all other query parameters kept identical.
- The category parameter accepts specific medium tags such as digital_art, traditional_art, photography, or fan_art.

### Pricing

$0.002084 per block of 30 rows: the default 30 rows cost $0.002084, up to 100 rows per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/deviantart/search.json`](../../../catalog/models/deviantart/search.json) · Store page: https://www.sandbase.ai/model/deviantart/search
