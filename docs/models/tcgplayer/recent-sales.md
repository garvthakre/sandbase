# TCGplayer US Recent Sales API: pricing, parameters and code examples

`tcgplayer/recent-sales` · data API · TCGplayer US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tcgplayer-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tcgplayer%2Frecent-sales#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Actual transaction prices for a known productId, newest first.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tcgplayer%2Frecent-sales#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tcgplayer%2Frecent-sales#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tcgplayer/recent-sales", "product_id": 704143}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tcgplayer/recent-sales', {'product_id': 704143})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tcgplayer/recent-sales", {
  "product_id": 704143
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
	result, err := c.Run(ctx, "tcgplayer/recent-sales", sandbase.Params{
		"product_id": 704143,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tcgplayer/recent-sales` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Sales to return, 1-25; default 25.  |
| `product_id` | number | yes | TCGplayer productId, the number in https://www.tcgplayer.com/product/{productId}.  |
| `listing_type` | string |  | Restrict to listings with or without photos; default All.  |

## Details

This API retrieves the most recent completed sales for a specified TCGplayer product, ordered from newest to oldest. It requires a numeric TCGplayer product ID and accepts optional filters for result limits and listing types.

### Use cases

- Track real-time transaction prices for high-volume trading cards.
- Compare realized purchase prices against active listings retrieved via [tcgplayer/listings](listings.md).
- Analyze recent demand variations across different card conditions and printings.
- Verify buyer shipping costs and transaction volume for a single product over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tcgplayer/recent-sales" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": 704143}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Sales to return, 1-25; default 25. |
| `listing_type` | string | No | Restrict to listings with or without photos; default All. |
| `product_id` | number | Yes | TCGplayer productId, the number in https://www.tcgplayer.com/product/{productId}. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "US",
  "currency": "USD",
  "limit": 25,
  "listing_type": "All",
  "observed_at_ms": 1798477187007,
  "product_id": 704143,
  "result_count": 5,
  "sales": [
    {
      "condition": "Unopened",
      "custom_listing_id": "0",
      "language": "English",
      "listing_type": "ListingWithoutPhotos",
      "order_date": "2026-12-28T16:55:28.803+00:00",
      "printing": "Normal",
      "purchase_price": 115,
      "quantity": 1,
      "shipping_price": 12.99,
      "title": "30th Celebration Elite Trainer Box"
    }
  ],
  "total_results": 5,
  "url": "https://www.tcgplayer.com/product/704143"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product_id` | The numeric TCGplayer identifier for the product queried. |
| `result_count` | The total number of completed sale records returned in the sales array. |
| `sales[].order_date` | The ISO 8601 timestamp indicating when the transaction occurred. |
| `sales[].purchase_price` | The item sale price in USD, excluding shipping costs. |
| `sales[].shipping_price` | The shipping cost charged for the order in USD. |
| `sales[].quantity` | The number of units purchased in the transaction. |
| `sales[].condition` | The physical condition grade of the product, such as Unopened or Near Mint. |
| `sales[].printing` | The card printing variant, such as Normal or Foil. |

### Notes

- The API returns up to 25 recent transactions per request and does not support pagination cursors to access older historical sales.
- Use [tcgplayer/price-history](price-history.md) if you need aggregated historical price trends rather than individual transaction records.
- The `listing_type` parameter defaults to 'All', but it can filter for listings with or without user-uploaded photos.
- Data comes from TCGplayer US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tcgplayer/recent-sales.json`](../../../catalog/models/tcgplayer/recent-sales.json) · Store page: https://www.sandbase.ai/model/tcgplayer/recent-sales
