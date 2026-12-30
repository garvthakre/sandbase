# Slickdeals Search Deals API: pricing, parameters and code examples

`slickdeals/search-deals` · data API · Slickdeals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/slickdeals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=slickdeals%2Fsearch-deals#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Slickdeals deal threads by keyword query. Retrieve up to 25 matching community deals sorted newest first from thread titles and initial posts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=slickdeals%2Fsearch-deals#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=slickdeals%2Fsearch-deals#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "slickdeals/search-deals", "query": "laptop"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('slickdeals/search-deals', {'query': 'laptop'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("slickdeals/search-deals", {
  "query": "laptop"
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
	result, err := c.Run(ctx, "slickdeals/search-deals", sandbase.Params{
		"query": "laptop",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/slickdeals/search-deals` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Words that must all appear in the deal post, e.g. 'discount tire presidents day'; a phrase in double quotes is matched as written. Must contain a non-whitespace character.  |

## Details

This API searches Slickdeals deal threads using keyword queries and returns up to 25 matching deals sorted newest first. Every word in the query must be present in the thread title or initial post. If no matching deals are found, it returns an empty list.

### Use cases

- Search for current and historical discounts on a specific product model or brand name.
- Find recent deals posted for a specific retailer like Costco or Walmart.
- Monitor newly posted community discounts matching targeted keywords.
- Research past pricing trends for seasonal promotion phrases like 'Presidents Day'.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/slickdeals/search-deals" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "laptop"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Words that must all appear in the deal post, e.g. 'discount tire presidents day'; a phrase in double quotes is matched as written. Must contain a non-whitespace character. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "deals": [
    {
      "author": "ppxyz1",
      "category": "Forum",
      "coupon_code": null,
      "id": "20599413",
      "image_url": "https://static.slickdealscdn.com/attachment/5/7/4/5/9/6/3/300x300/23101341.thumb",
      "posted_at": "2026-12-28T15:35:26Z",
      "price": 15.97,
      "price_text": "$15.97",
      "store_domain": "walmart.com",
      "store_slug": "walmart",
      "summary": "Walmart [walmart.com] has *Protégé 15\" Laptop Backpack / Tote Bag (Blue)* on sale for *$15.97*. Shipping is free w/ Walmart+ ($1 trial available [walmart.com...",
      "thumb_score": -2,
      "title": "Protégé 15\" Laptop Backpack / Tote Bag (Blue) $15.97 + Free Shipping w/ Walmart+ or on $35+",
      "url": "https://slickdeals.net/f/20599413-prot-g-15-laptop-backpack-tote-bag-blue-15-97-free-shipping-w-walmart-or-on-35"
    }
  ],
  "observed_at_ms": 1798474157104,
  "query": "laptop",
  "source_url": "https://slickdeals.net/newsearch.php?q=%2Blaptop&searcharea=deals&searchin=first&rss=1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of deal objects returned in the current response array. |
| `deals[].id` | The unique numeric thread identifier assigned by Slickdeals as a string. |
| `deals[].title` | The full headline text of the deal thread. |
| `deals[].posted_at` | The timestamp when the deal was posted, formatted in ISO 8601 UTC. |
| `deals[].price` | The numeric discounted price extracted from the post, or null if unparsed. |
| `deals[].price_text` | The price as originally formatted and displayed in the thread, including currency symbols. |
| `deals[].thumb_score` | The net community voting score (upvotes minus downvotes) as an integer. |
| `deals[].store_domain` | The merchant website domain hosting the deal, or null if not identified. |
| `deals[].url` | The canonical URL to the deal thread on Slickdeals. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the search query was executed. |

### Notes

- Queries require at least one non-whitespace character; enclose exact multi-word terms in double quotes to preserve order.
- Results include expired and archived threads and return a maximum of 25 items per request without pagination.
- For broad site-wide highlights rather than search terms, use [slickdeals/frontpage-deals](frontpage-deals.md).
- To retrieve individual deal thread details by ID, use [slickdeals/get-deal](get-deal.md).
- Data comes from Slickdeals and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/slickdeals/search-deals.json`](../../../catalog/models/slickdeals/search-deals.json) · Store page: https://www.sandbase.ai/model/slickdeals/search-deals
