# Mercari US listings Item API: pricing, parameters and code examples

`mercari-us/item` · data API · Mercari US listings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mercari-us-listings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mercari-us%2Fitem#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get pricing, seller metrics, descriptions, and shipping specifications for a single Mercari US listing using an item ID or URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mercari-us%2Fitem#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mercari-us%2Fitem#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mercari-us/item", "item_id": "m11956119761"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mercari-us/item', {'item_id': 'm11956119761'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mercari-us/item", {
  "item_id": "m11956119761"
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
	result, err := c.Run(ctx, "mercari-us/item", sandbase.Params{
		"item_id": "m11956119761",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mercari-us/item` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A www.mercari.com/us/item/m{id}/ URL.  |
| `item_id` | string |  | Mercari item id, e.g. "m11956119761". Pattern: ^m[0-9]{6,15}$.  |

## Details

This API retrieves details for a single Mercari US listing, including pricing, description, seller metrics, and shipping specifications. It accepts either a Mercari item identifier or a full Mercari US item web URL as input.

### Use cases

- Verify current listing status and total buyer costs before initiating a purchase.
- Track resale prices and final sale dates for specific used or collectible items.
- Audit seller trust signals such as ratings count, sales volume, and verification status.
- Extract image URLs and item descriptions to populate external inventory catalogs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mercari-us/item" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"item_id": "m11956119761"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `item_id` | string | No | Mercari item id, e.g. "m11956119761". Pattern: ^m[0-9]{6,15}$. |
| `url` | string | No | A www.mercari.com/us/item/m{id}/ URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brand": {
    "id": 4591,
    "name": "Nintendo"
  },
  "category": {
    "id": 1613,
    "name": "Action Figures"
  },
  "category_path": [
    "Toys & Collectibles"
  ],
  "condition": "New",
  "currency": "USD",
  "description": "BRAND NEW FACTORY SEALED\nI usually ship same or next business day. Your order will be shipped with care.\n\nBUY WITH CONFIDENCE!\nTRUSTED & EXPERIENCED SELLER\n⭐...",
  "id": "m11956119761",
  "likes": 12,
  "listed_at": "2026-12-07T02:31:43Z",
  "name": "HORI Electric Ocarina of Time for Zelda Ocarina Of Time Switch 2 US NIB SEALED",
  "observed_at_ms": 1798476424307,
  "original_price": 99.99,
  "photos": [
    {
      "thumbnail_url": "https://u-mercari-images.mercdn.net/photos/m11956119761_1.jpg?1796610703&width=200&height=200",
      "url": "https://u-mercari-images.mercdn.net/photos/m11956119761_1.jpg?1796610703"
    }
  ],
  "price": 80.99,
  "seller": {
    "id": 838724353,
    "id_verified": true,
    "joined_at": "2022-04-07T08:18:47Z",
    "listings_count": 4992,
    "name": "Bricks Thrift",
    "pro_seller": false,
    "rating_average": 5,
    "rating_count": 1273,
    "sales_count": 1264,
    "username": "brickss"
  },
  "shipping": {
    "fee": 13.99,
    "payer": "buyer",
    "service": "USPS Ground Advantage",
    "ships_from": "Texas",
    "weight_class": "3 lb"
  },
  "size": null,
  "sold": true,
  "sold_at": "2026-12-08T15:11:15Z",
  "status": "sold_out",
  "total_price": 91.99,
  "updated_at": "2026-12-13T00:01:28Z",
  "url": "https://www.mercari.com/us/item/m11956119761/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique Mercari item identifier, starting with an 'm' prefix. |
| `status` | Current availability status of the listing, such as 'sold_out'. |
| `price` | The current listing price in USD, excluding shipping and fees. |
| `total_price` | The final total price paid by the buyer including item price and applied fees. |
| `category_path[]` | Ordered hierarchical category names from top-level section to specific subcategory. |
| `photos[].url` | Full-size direct image URL for the listing photograph. |
| `seller.rating_count` | Total number of review ratings the seller has received. |
| `shipping.payer` | Party responsible for shipping costs, typically 'buyer' or 'seller'. |
| `sold_at` | ISO 8601 timestamp indicating when the item was purchased, or null if unsold. |

### Notes

- You can identify items using either the 'item_id' parameter (matching the pattern `^m[0-9]{6,15}$`) or a full 'url'.
- Sold items remain accessible via this endpoint and will retain historical pricing and transaction timestamps.
- You can obtain listing IDs and URLs across categories using the [mercari-us/search](search.md) API.
- Data comes from Mercari US listings and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mercari-us/item.json`](../../../catalog/models/mercari-us/item.json) · Store page: https://www.sandbase.ai/model/mercari-us/item
