# DealNews Trending Deals API: pricing, parameters and code examples

`dealnews/trending-deals` · data API · DealNews · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dealnews.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dealnews%2Ftrending-deals#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Today's best or trending deals across all stores.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dealnews%2Ftrending-deals#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dealnews%2Ftrending-deals#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dealnews/trending-deals"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dealnews/trending-deals', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dealnews/trending-deals", {});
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
	result, err := c.Run(ctx, "dealnews/trending-deals", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dealnews/trending-deals` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `feed` | string |  | hot (popular now), newest, or staff_picks (DealNews creator picks).  |

## Details

The DealNews Trending Deals API retrieves current front-page deals across all retailers, returning approximately 40 to 50 items per call. It accepts an optional feed type to sort by popularity, recency, or editor recommendations. Each deal entry includes store information, titles, summaries, timestamps, and pricing details when available.

### Use cases

- Populate a daily deals widget or front-page trending section for an e-commerce aggregator.
- Monitor newly posted discounts across multiple retail stores in near real time.
- Highlight editor-curated bargains and staff recommendations in a shopping newsletter.
- Track store-wide sales and promotional events to compare discount depths across competing retailers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dealnews/trending-deals" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `feed` | string | No | hot (popular now), newest, or staff_picks (DealNews creator picks). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 49,
  "deals": [
    {
      "category": "Sports & Fitness",
      "coupon_code": null,
      "deal_type": "sale",
      "expires_at": "2027-03-28T06:33:47-04:00",
      "id": "22540044",
      "image_url": "https://d.dlnws.com/64599/1798297129-73137d54-61d1-4526-bff4-540bba3af41d.avif?h=250&w=250",
      "list_price": null,
      "posted_at": "2026-12-28T05:33:47-05:00",
      "price": null,
      "price_text": null,
      "staff_pick": false,
      "store": "REI",
      "summary": "REI has more than 5,500 items marked down, including the REI Co-op Sahara Shade Hoodie for men at $21, down from $60. Name brands are in the mix too, such as...",
      "title": "REI End of Year Deals: Up to 82% off + shipping varies",
      "url": "https://www.dealnews.com/REI-End-of-Year-Deals-Up-to-82-off-shipping-varies/22540044.html"
    }
  ],
  "feed": "hot",
  "observed_at_ms": 1798474008310,
  "source_url": "https://www.dealnews.com/?rss=1&sort=hotness"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of deal objects returned in the response list. |
| `feed` | The active feed sort type requested, such as 'hot', 'newest', or 'staff_picks'. |
| `observed_at_ms` | The timestamp when the data was retrieved, represented in Unix epoch milliseconds. |
| `deals[].id` | The unique string identifier for the deal on DealNews. |
| `deals[].title` | The headline of the deal, often summarizing the discount percentage, store name, or shipping details. |
| `deals[].store` | The name of the merchant or retail brand offering the deal. |
| `deals[].summary` | A short text summary describing featured items and discount terms. |
| `deals[].category` | The product or department category associated with the deal. |
| `deals[].posted_at` | The publication date and time formatted as an ISO 8601 string with timezone offset. |
| `deals[].expires_at` | The deal expiration date and time formatted as an ISO 8601 string with timezone offset. |

### Notes

- Accepts the parameter 'feed' with values 'hot' (default), 'newest', or 'staff_picks'.
- Returns a fixed batch of approximately 40 to 50 deals per request without offset-based pagination.
- Pricing fields like 'price', 'list_price', and 'coupon_code' can be null when the deal refers to a storewide sale rather than a single specific product.
- To view offers for a specific merchant, use [dealnews/store-deals](store-deals.md), or retrieve full deal details with [dealnews/get-deal](get-deal.md).
- Data comes from DealNews and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dealnews/trending-deals.json`](../../../catalog/models/dealnews/trending-deals.json) · Store page: https://www.sandbase.ai/model/dealnews/trending-deals
