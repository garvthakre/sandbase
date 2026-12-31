# RedFlagDeals Deal Details API: pricing, parameters and code examples

`redflagdeals/get-deal` · data API · RedFlagDeals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/redflagdeals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=redflagdeals%2Fget-deal#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Reading a deal's details and what the community says about it (price-match notes, stock, YMMV reports).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=redflagdeals%2Fget-deal#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=redflagdeals%2Fget-deal#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "redflagdeals/get-deal", "topic_id": 2837494}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('redflagdeals/get-deal', {'topic_id': 2837494})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("redflagdeals/get-deal", {
  "topic_id": 2837494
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
	result, err := c.Run(ctx, "redflagdeals/get-deal", sandbase.Params{
		"topic_id": 2837494,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/redflagdeals/get-deal` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Topic URL, such as https://forums.redflagdeals.com/some-deal-2828619/ or a viewtopic.php?t= link.  |
| `page` | number |  | 1-based page.  |
| `per_page` | number |  | Items per page (the API accepts 6 to 40).  |
| `topic_id` | number |  | Topic id from hot_deals or search_deals.  |

## Details

This API retrieves detailed metadata and community forum posts for a specific RedFlagDeals deal thread. It requires either a numeric thread identifier or a forum URL to look up the discussion. The response includes core deal attributes—such as the retailer, current price, and vote score—alongside paginated forum replies.

### Use cases

- Extracting community comments to verify stock availability or price-match feasibility across retail stores.
- Monitoring price history and sentiment shifts by analyzing reply timestamps and community upvote counts.
- Retrieving outbound store deal links and thumbnail images for specific consumer promotions.
- Tracking deal engagement metrics such as total views, reply counts, and community scores over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/redflagdeals/get-deal" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"topic_id": 2837494}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page. |
| `per_page` | number | No | Items per page (the API accepts 6 to 40). |
| `topic_id` | number | No | Topic id from hot_deals or search_deals. |
| `url` | string | No | Topic URL, such as https://forums.redflagdeals.com/some-deal-2828619/ or a viewtopic.php?t= link. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "description": "Last gen now, but ANC model for $119.00 is very good. Airpods 5 have built in ANC but are around $170. So if you're looking for airpods with ANC, this is you...",
  "next_page": 2,
  "observed_at_ms": 1798477327801,
  "page": 1,
  "post_total": 33,
  "posts": [
    {
      "author": "BigDealsGuy",
      "body_text": "Last gen now, but ANC model for $119.00 is very good. Airpods 5 have built in ANC but are around $170. So if you're looking for airpods with ANC, this is you...",
      "edited_at": null,
      "links": [],
      "number": 1,
      "post_id": 41445704,
      "posted_at": "2026-12-21T08:41:50+00:00",
      "votes_down": 1,
      "votes_up": 44
    }
  ],
  "source_url": "https://forums.redflagdeals.com/api/topics/2837494",
  "topic": {
    "author": "BigDealsGuy",
    "deal_url": "http://click.linksynergy.com/deeplink?id=CAqD7bLWUPI&mid=36751&murl=https%3A%2F%2Fwww.walmart.ca%2Fen%2Fip%2FApple-AirPods-4-with-Active-Noise-Cancellation%2...",
    "dealer": "Walmart",
    "expires_at": null,
    "forum": "hot_deals",
    "forum_id": 9,
    "image_url": "https://f.dam-img.rfdcontent.com/cms/012/210/275/600x600_smart_fit.jpg",
    "label": null,
    "last_post_at": "2026-12-24T01:20:05+00:00",
    "original_price": null,
    "pinned": false,
    "posted_at": "2026-12-21T08:41:50+00:00",
    "price": "CA $119.00",
    "replies": 32,
    "sale_info": null,
    "savings": null,
    "score": 43,
    "title": "Apple AirPods 4 with Active Noise Cancellation - $119.00",
    "topic_id": 2837494,
    "url": "https://forums.redflagdeals.com/walmart-apple-airpods-4-active-noise-cancellation-119-00-2837494/",
    "views": 7148,
    "votes_down": 1,
    "votes_up": 44
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `post_total` | The total number of posts published in the discussion thread. |
| `next_page` | The page number for the subsequent batch of posts, or null if on the final page. |
| `posts[].post_id` | The unique numeric identifier for an individual post within the thread. |
| `posts[].body_text` | The plain text content of the user post. |
| `posts[].posted_at` | The publication date and time of the post in ISO 8601 UTC format. |
| `topic.dealer` | The name of the retailer or merchant offering the deal. |
| `topic.deal_url` | The external destination URL linking to the product on the retailer's website. |
| `topic.score` | The net community rating of the deal, calculated as upvotes minus downvotes. |
| `topic.views` | The total number of views accumulated by the deal thread. |

### Notes

- Provide either `topic_id` or `url` to identify the deal thread; topic IDs can be discovered using [redflagdeals/hot-deals](hot-deals.md) or [redflagdeals/search-deals](search-deals.md).
- Pagination for replies uses 1-based indexing via `page`, and `per_page` accepts integers between 6 and 40.
- Pricing, savings, and expiration fields inside the `topic` object return `null` if not specified by the original poster.
- Data comes from RedFlagDeals and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/redflagdeals/get-deal.json`](../../../catalog/models/redflagdeals/get-deal.json) · Store page: https://www.sandbase.ai/model/redflagdeals/get-deal
