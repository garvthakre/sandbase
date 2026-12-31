# DealSea Deal Details API: pricing, parameters and code examples

`dealsea/get-deal` · data API · DealSea · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dealsea.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dealsea%2Fget-deal#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After a listing, or when the user pastes a dealsea.com/view-deal/ URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dealsea%2Fget-deal#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dealsea%2Fget-deal#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dealsea/get-deal", "deal_id": "2001155"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dealsea/get-deal', {'deal_id': '2001155'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dealsea/get-deal", {
  "deal_id": "2001155"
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
	result, err := c.Run(ctx, "dealsea/get-deal", sandbase.Params{
		"deal_id": "2001155",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dealsea/get-deal` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A dealsea.com/view-deal/<id> URL.  |
| `deal_id` | string |  | Deal id, the number in a /view-deal/<id> URL. Pattern: ^[0-9]+$.  |

## Details

This API returns comprehensive details for an individual DealSea post, including the product title, headline price, complete deal description, store information, and editor metadata. It requires either a numeric deal identifier or a full DealSea deal URL as input.

### Use cases

- Fetching the full text instructions and promo code for an item retrieved from a deal feed.
- Resolving deal details when an end user submits or pastes a dealsea.com deal URL.
- Extracting merchant domain and product image links for automated price alerts.
- Auditing editor attribution and post timestamps for specific deals over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dealsea/get-deal" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"deal_id": "2001155"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `deal_id` | string | No | Deal id, the number in a /view-deal/<id> URL. Pattern: ^[0-9]+$. |
| `url` | string | No | A dealsea.com/view-deal/<id> URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "coupon_code": null,
  "deal_id": "2001155",
  "description": "Amazon has 22.6-Oz Campbell's Condensed Cream of Chicken Soup (Family Size) for $1.08 - 5% with subscribe = $1.03. Shipping is free with Prime or on $35+.",
  "image_url": "https://i.dealsea.com/images/prod/24/1/1704284568.jpg",
  "observed_at_ms": 1798477174829,
  "posted_at": "2026-12-28T10:36:00-05:00",
  "posted_by": "mutongo",
  "posted_text": "Posted December 28, 2026 at 10:36 AM EST",
  "price": 1,
  "price_text": "$1",
  "store": "Amazon",
  "store_domain": "amazon.com",
  "title": "22.6-Oz Campbell's Condensed Cream of Chicken Soup (Family Size)",
  "url": "https://dealsea.com/view-deal/2001155"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `deal_id` | Numeric identifier for the deal as a string. |
| `title` | Headline title of the deal post. |
| `description` | Full report write-up explaining the discount terms, coupon requirements, and shipping thresholds. |
| `price` | Headline price value as a number. |
| `coupon_code` | Quoted promotional code required for the deal, or null if none is needed. |
| `store` | Display name of the merchant offering the deal. |
| `store_domain` | Web domain of the merchant, such as "amazon.com". |
| `posted_at` | ISO 8601 timestamp with timezone offset indicating when the deal was published. |
| `image_url` | Direct URL to the primary product image. |

### Notes

- Requests accept either a numeric `deal_id` (matching pattern `^[0-9]+$`) or a full `url` string pointing to a `dealsea.com/view-deal/<id>` page.
- The `coupon_code` field will return `null` if the deal does not require a manual promo code.
- To retrieve IDs for recent or searched deals, use [dealsea/list-deals](list-deals.md) or [dealsea/search-deals](search-deals.md).
- Data comes from DealSea and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dealsea/get-deal.json`](../../../catalog/models/dealsea/get-deal.json) · Store page: https://www.sandbase.ai/model/dealsea/get-deal
