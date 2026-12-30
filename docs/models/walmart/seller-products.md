# Walmart Seller Products API: pricing, parameters and code examples

`walmart/seller-products` · data API · Walmart · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/walmart.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=walmart%2Fseller-products#inspect)

**Price:** variable (reference: $0.00085) · **Modes:** sync

List products sold by a specific Walmart Marketplace seller using their seller ID. Results include product identifiers, titles, prices, ratings, stock status, and image links.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.00085**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=walmart%2Fseller-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=walmart%2Fseller-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "walmart/seller-products", "sellerId": "101074895"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('walmart/seller-products', {'sellerId': '101074895'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("walmart/seller-products", {
  "sellerId": "101074895"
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
	result, err := c.Run(ctx, "walmart/seller-products", sandbase.Params{
		"sellerId": "101074895",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/walmart/seller-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | Pagination cursor: pass the previous response's nextCursor; omit for the first page.  |
| `sellerId` | string | yes | Walmart seller id: the number in the storefront address https://www.walmart.com/seller/<sellerId>, e.g. 101074895. Walmart Seller returns it.  |

## Details

This API retrieves the product catalog of a specific Walmart Marketplace seller, returning roughly 40 items per page. Each entry provides product details including item IDs, pricing, ratings, review counts, stock availability, and listing URLs. Requests require a seller ID and accept an optional cursor for pagination.

### Use cases

- Monitor catalog additions and pricing changes across competitor storefronts.
- Track out-of-stock rates across specific merchant inventories.
- Aggregate review counts and average ratings for a merchant's inventory.
- Build an inventory browsing interface for specific third-party sellers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/walmart/seller-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"sellerId": "101074895"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `sellerId` | string | Yes | Walmart seller id: the number in the storefront address https://www.walmart.com/seller/<sellerId>, e.g. 101074895. Walmart Seller returns it. |
| `cursor` | string | No | Pagination cursor: pass the previous response's nextCursor; omit for the first page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "items": [
      {
        "currency": "USD",
        "image": "https://i5.walmartimages.com/seo/DAYBETTER-Led-Strip-Lights-100ft-Light-Strips-with-App-Control-Remote-RGB-Led-Lights-for-Bedroom-Music-Sync-Color-Changing-L...",
        "inStock": true,
        "itemId": "789645906",
        "price": 9.99,
        "rating": 4.2,
        "reviewsCount": 16259,
        "sellerName": "DAYBETTER US",
        "title": "DAYBETTER Led Strip Lights, 100ft Light Strips with App Control Remote, 5050 RGB Led Lights for Bedroom, Music Sync Color Changing Lights for Room Party",
        "url": "https://www.walmart.com/ip/789645906",
        "wasPrice": null
      }
    ],
    "nextCursor": "cur_H1KDknxRho_zlq2EKhXjww"
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data.items[].itemId` | Unique numeric identifier for the product on Walmart. |
| `data.items[].title` | Full title of the product listing. |
| `data.items[].price` | Current listing price of the product. |
| `data.items[].wasPrice` | Previous listing price prior to any discount, or null if not marked down. |
| `data.items[].currency` | Three-letter currency code for the item price. |
| `data.items[].inStock` | Boolean indicator of whether the item is available for order. |
| `data.items[].rating` | Average customer review rating score. |
| `data.items[].reviewsCount` | Total count of customer reviews submitted for the item. |
| `data.items[].url` | Direct URL to the product detail page on Walmart. |
| `data.nextCursor` | Pagination token to provide in the subsequent request to fetch the next page of results. |

### Notes

- The sellerId parameter is the numeric identifier found in the seller storefront address (https://www.walmart.com/seller/<sellerId>).
- Omit the cursor parameter on the initial request to fetch the first page.
- Pass the value from data.nextCursor into the cursor parameter to retrieve subsequent pages.

### Pricing

Billed at the data source's reported cost for the call, at most $0.00085 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/walmart/seller-products.json`](../../../catalog/models/walmart/seller-products.json) · Store page: https://www.sandbase.ai/model/walmart/seller-products
