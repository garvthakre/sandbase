# RedFlagDeals Search Deals API: pricing, parameters and code examples

`redflagdeals/search-deals` · data API · RedFlagDeals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/redflagdeals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=redflagdeals%2Fsearch-deals#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Finding past or current Canadian deals for a product, brand or store.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=redflagdeals%2Fsearch-deals#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=redflagdeals%2Fsearch-deals#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "redflagdeals/search-deals", "query": "airpods"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('redflagdeals/search-deals', {'query': 'airpods'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("redflagdeals/search-deals", {
  "query": "airpods"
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
	result, err := c.Run(ctx, "redflagdeals/search-deals", sandbase.Params{
		"query": "airpods",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/redflagdeals/search-deals` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page.  |
| `forum` | string |  | Forum to search, or all.  |
| `query` | string | yes | Keywords.  |
| `per_page` | number |  | Items per page (the API accepts 6 to 40).  |

## Details

This API searches RedFlagDeals forum deal topics by keyword, sorted with the newest threads first. It requires a search query string and accepts optional parameters to filter by forum or paginate through results. It returns a list of matching topics along with thread metrics such as net vote score, reply counts, view counts, and topic URLs.

### Use cases

- Finding historical discount pricing and past promotions in Canada for a specific product model or SKU.
- Checking recent community deal submissions for a particular store or brand.
- Monitoring competitor promotions and community reception across Canadian retail deals.
- Building deal-alert services that notify users when keywords appear in new deal threads.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/redflagdeals/search-deals" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "airpods"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `forum` | string | No | Forum to search, or all. |
| `page` | number | No | 1-based page. |
| `per_page` | number | No | Items per page (the API accepts 6 to 40). |
| `query` | string | Yes | Keywords. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 9,
  "forum": "hot_deals",
  "next_page": 2,
  "observed_at_ms": 1798474288972,
  "page": 1,
  "query": "airpods",
  "source_url": "https://forums.redflagdeals.com/api/search/topics?text=airpods&forum_id%5B%5D=9&per_page=20&page=1",
  "topics": [
    {
      "author": "BigDealsGuy",
      "deal_url": null,
      "dealer": null,
      "expires_at": null,
      "forum": "hot_deals",
      "forum_id": 9,
      "image_url": null,
      "label": null,
      "last_post_at": "2026-12-24T01:20:05+00:00",
      "original_price": null,
      "pinned": false,
      "posted_at": "2026-12-21T08:41:50+00:00",
      "price": null,
      "replies": 32,
      "sale_info": null,
      "savings": null,
      "score": 43,
      "title": "Apple AirPods 4 with Active Noise Cancellation - $119.00",
      "topic_id": 2837494,
      "url": "https://forums.redflagdeals.com/walmart-apple-airpods-4-active-noise-cancellation-119-00-2837494/",
      "views": 7142,
      "votes_down": null,
      "votes_up": null
    }
  ],
  "total": 86
}
```

### Response fields

| Field | Meaning |
|---|---|
| `topics[].topic_id` | Unique integer identifier for the deal topic. |
| `topics[].title` | Title of the forum topic, typically containing the store name, product description, and price. |
| `topics[].score` | Net community vote score for the deal, which can be positive or negative. |
| `topics[].replies` | Total count of user replies posted in the thread. |
| `topics[].views` | Total number of times the thread has been viewed. |
| `topics[].posted_at` | Timestamp when the deal topic was created, in ISO 8601 format. |
| `topics[].last_post_at` | Timestamp of the most recent reply in the thread, in ISO 8601 format. |
| `topics[].url` | Direct URL to the topic thread on the RedFlagDeals website. |
| `total` | Total count of matching topics found across the forum. |

### Notes

- Search terms under three characters are ignored, and matches must appear as whole words in the topic title, retailer name, or original post.
- Pagination is configured using `page` (1-based index) and `per_page`, which accepts between 6 and 40 items per request.
- Search results provide a consolidated net `score` rather than separate upvote and downvote counts, and structured retailer fields are generally null.
- To view overall trending deals without keyword filters, use [redflagdeals/hot-deals](hot-deals.md), or retrieve full thread metadata using [redflagdeals/get-deal](get-deal.md).
- Data comes from RedFlagDeals and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/redflagdeals/search-deals.json`](../../../catalog/models/redflagdeals/search-deals.json) · Store page: https://www.sandbase.ai/model/redflagdeals/search-deals
