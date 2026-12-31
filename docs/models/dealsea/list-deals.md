# DealSea Daily Deals API: pricing, parameters and code examples

`dealsea/list-deals` · data API · DealSea · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dealsea.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dealsea%2Flist-deals#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here for today's deals.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dealsea%2Flist-deals#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dealsea%2Flist-deals#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dealsea/list-deals"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dealsea/list-deals', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dealsea/list-deals", {});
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
	result, err := c.Run(ctx, "dealsea/list-deals", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dealsea/list-deals` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number.  |

## Details

This API returns the latest deals posted to DealSea's front page, ordered newest first with up to 50 items per page. Each entry includes headline pricing, store names, descriptions, and coupon codes. It accepts an optional 1-based page number parameter for pagination.

### Use cases

- Ingest new retail promotions into an automated deal aggregation feed.
- Monitor active discount codes and headline prices across major online merchants.
- Build a daily deals dashboard displaying recent markdowns and user comment counts.
- Collect deal identifiers to retrieve full posting timestamps and merchant domains.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dealsea/list-deals" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page number. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": null,
  "count": 50,
  "deals": [
    {
      "comments_count": 0,
      "coupon_code": null,
      "deal_id": "2001155",
      "description": "Amazon has 22.6-Oz Campbell's Condensed Cream of Chicken Soup (Family Size) for $1.08 - 5% with subscribe = $1.03. Shipping is free with Prime or on $35+.",
      "image_url": "https://i.dealsea.com/images/prod/24/1/1704284568.jpg",
      "price": 1,
      "price_text": "$1",
      "store": "Amazon",
      "title": "22.6-Oz Campbell's Condensed Cream of Chicken Soup (Family Size)",
      "url": "https://dealsea.com/view-deal/2001155"
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798473920137,
  "page": 1,
  "query": null,
  "source_url": "https://dealsea.com/",
  "title": null,
  "total_count": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `page` | The current 1-based page number of the results. |
| `next_page` | The page number for the subsequent batch of deals, or null if no further pages exist. |
| `count` | The number of deal items returned in the current response. |
| `deals[].deal_id` | Unique string identifier for the deal. |
| `deals[].title` | Short headline or product name for the deal. |
| `deals[].price` | Numeric sale price parsed from the deal listing. |
| `deals[].store` | Name of the retailer or marketplace offering the deal. |
| `deals[].coupon_code` | Promo or coupon code required to get the deal price, or null if not applicable. |
| `deals[].comments_count` | Total count of user comments posted on the deal. |

### Notes

- Results are paginated in batches of up to 50 deals using the 1-based `page` request parameter.
- Pass `deals[].deal_id` to [dealsea/get-deal](get-deal.md) to fetch the posting timestamp, store domain, and outbound affiliate links.
- To retrieve deals filtered by keyword or department instead of the front-page feed, use [dealsea/search-deals](search-deals.md) or [dealsea/list-category-deals](list-category-deals.md).
- Data comes from DealSea and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dealsea/list-deals.json`](../../../catalog/models/dealsea/list-deals.json) · Store page: https://www.sandbase.ai/model/dealsea/list-deals
