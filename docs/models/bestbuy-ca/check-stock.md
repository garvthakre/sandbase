# Best Buy Canada Stock Availability API: pricing, parameters and code examples

`bestbuy-ca/check-stock` · data API · Best Buy Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/best-buy-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bestbuy-ca%2Fcheck-stock#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Is this product in stock online, or for pickup near a Canadian postal code or at a given store, and when would it arrive.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bestbuy-ca%2Fcheck-stock#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bestbuy-ca%2Fcheck-stock#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bestbuy-ca/check-stock", "sku": "15632604"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bestbuy-ca/check-stock', {'sku': '15632604'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bestbuy-ca/check-stock", {
  "sku": "15632604"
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
	result, err := c.Run(ctx, "bestbuy-ca/check-stock", sandbase.Params{
		"sku": "15632604",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bestbuy-ca/check-stock` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sku` | string | yes | Web code at the end of the product address, e.g. 19791103.  |
| `store_ids` | array |  | Stores to check instead of the nearest ones.  |
| `postal_code` | string |  | Full Canadian postal code, e.g. H3A 0G4. Adds delivery, and the nearest stores unless store_ids is given.  |
| `nearby_stores` | number |  | How many of the nearest stores to check, within 50 km. Default 5; 0 for delivery only.  |

## Details

This API checks inventory, pricing, and fulfillment options for a specific product on Best Buy Canada. It returns online stock quantities, delivery estimates, and local in-store pickup availability. It requires a product SKU, with optional parameters for Canadian postal codes and specific store IDs.

### Use cases

- Check whether an item is available online and how many units remain in stock.
- Determine if a product can be picked up at Best Buy stores within 50 km of a postal code.
- Verify current Canadian dollar pricing and seller details for a specific item.
- Estimate delivery eligibility and arrival dates for a target Canadian address.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bestbuy-ca/check-stock" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"sku": "15632604"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `nearby_stores` | number | No | How many of the nearest stores to check, within 50 km. Default 5; 0 for delivery only. |
| `postal_code` | string | No | Full Canadian postal code, e.g. H3A 0G4. Adds delivery, and the nearest stores unless store_ids is given. |
| `sku` | string | Yes | Web code at the end of the product address, e.g. 19791103. |
| `store_ids` | array<string> | No | Stores to check instead of the nearest ones. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "carrier_plan": false,
  "currency": "CAD",
  "delivery": null,
  "discount": null,
  "monthly_financing": null,
  "name": "Best Buy Essentials 1.83m (6 ft.) HDMI Cable - Only at Best Buy",
  "observed_at_ms": 1798474225338,
  "online": {
    "can_order": true,
    "not_shipped_to": [],
    "order_limit": null,
    "preorder_release_at": null,
    "quantity": 3336,
    "status": "in_stock"
  },
  "price": 9.99,
  "regular_price": null,
  "seller": {
    "marketplace": false,
    "name": "Best Buy",
    "seller_id": null
  },
  "sku": "15632604",
  "store_count": 0,
  "stores": [],
  "url": "https://www.bestbuy.ca/en-ca/product/best-buy-essentials-1-83m-6-ft-hdmi-cable-only-at-best-buy/15632604"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `sku` | The product web code identifier. |
| `name` | The full commercial title of the product. |
| `price` | The current selling price in Canadian dollars (CAD). |
| `currency` | The three-letter ISO currency code, typically CAD. |
| `online.status` | The online availability status string, such as 'in_stock'. |
| `online.quantity` | The total number of units available for purchase through the online warehouse. |
| `online.can_order` | Boolean indicating if the item can currently be placed in an online order. |
| `seller.name` | The merchant fulfilling the order, such as 'Best Buy' or a third-party marketplace seller. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the stock data was retrieved. |
| `url` | The direct canonical URL to the product page on Best Buy Canada. |

### Notes

- Retrieve product SKUs using [bestbuy-ca/search-products](search-products.md) or extract them from the end of product URLs.
- Providing a `postal_code` populates the `delivery` details and queries nearest stores within 50 km unless `store_ids` are explicitly passed.
- Setting `nearby_stores` to 0 restricts the response to delivery and online inventory without querying local store availability.
- Data comes from Best Buy Canada and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bestbuy-ca/check-stock.json`](../../../catalog/models/bestbuy-ca/check-stock.json) · Store page: https://www.sandbase.ai/model/bestbuy-ca/check-stock
