# Tweakers Pricewatch Product API: pricing, parameters and code examples

`tweakers/product` · data API · Tweakers Pricewatch · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tweakers-pricewatch.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tweakers%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Comparing Dutch shop prices, shipping costs and delivery times for one product found with search or pasted as a tweakers.net/pricewatch URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tweakers%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tweakers%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tweakers/product", "product_id": 1978140}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tweakers/product', {'product_id': 1978140})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tweakers/product", {
  "product_id": 1978140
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
	result, err := c.Run(ctx, "tweakers/product", sandbase.Params{
		"product_id": 1978140,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tweakers/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A tweakers.net Pricewatch product URL. Pattern: ^https?://(?:www\.)?tweakers\.net/pricewatch/[0-9]+(?:[/?#]\|$).  |
| `product_id` | number |  | Pricewatch product id, the number in https://tweakers.net/pricewatch/{id}/...  |

## Details

This API retrieves product details, specifications, and live retailer listings from a Tweakers Pricewatch product page. It accepts either a numeric Tweakers product ID or a full Pricewatch URL as an input parameter. The response includes structured metadata, product identifiers, rating scores, price boundaries in EUR, and individual merchant offers.

### Use cases

- Monitor price movements across Dutch retailers for a specific consumer electronics item.
- Compare total checkout costs by evaluating item base prices alongside merchant shipping fees.
- Track retail stock availability and delivery timelines for in-demand hardware.
- Extract structured hardware specifications and product identifiers like EANs and manufacturer SKUs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tweakers/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": 1978140}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product_id` | number | No | Pricewatch product id, the number in https://tweakers.net/pricewatch/{id}/... |
| `url` | string | No | A tweakers.net Pricewatch product URL. Pattern: ^https?://(?:www\.)?tweakers\.net/pricewatch/[0-9]+(?:[/?#]/$). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brand": "Apple",
  "breadcrumb": [
    "Smartphones"
  ],
  "category": "Smartphones",
  "country": "NL",
  "currency": "EUR",
  "eans": [
    "0195949035999"
  ],
  "highest_price": 899,
  "images": [
    "https://tweakers.net/ext/i/2006085380.jpeg"
  ],
  "lowest_price": 677,
  "name": "Apple iPhone 15, 128GB opslag Zwart",
  "observed_at_ms": 1798477272647,
  "offers": [
    {
      "condition": null,
      "delivery_indicator": "green",
      "price": 677,
      "refurbished": false,
      "shipping": 0,
      "shop_id": 9126,
      "shop_name": "PhoneMarket.nl",
      "shop_rating": 4.5,
      "shop_review_count": 131,
      "stock": "Op een werkdag besteld, morgen in huis",
      "total_price": 677
    }
  ],
  "product_id": 1978140,
  "rating": 4.49,
  "refurbished_count": 14,
  "review_count": 20,
  "shop_count": 14,
  "skus": [
    "MTP03QN/A"
  ],
  "specs": [
    {
      "name": "Serie besturingssysteem",
      "value": "Apple iOS 17"
    }
  ],
  "specs_summary": "6,1\" • 2556x1179 • 128GB",
  "url": "https://tweakers.net/pricewatch/1978140/apple-iphone-15-128gb-opslag-zwart.html"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product_id` | The unique numerical identifier for the product on Tweakers Pricewatch. |
| `eans[]` | List of 13-digit European Article Numbers associated with the product. |
| `lowest_price` | The lowest current base offer price available across all shops, in EUR. |
| `highest_price` | The highest current base offer price listed on the page, in EUR. |
| `offers[].shop_name` | The name of the merchant listing the product offer. |
| `offers[].total_price` | The combined total cost of the product offer including shipping, in EUR. |
| `offers[].stock` | The retailer's textual delivery estimate or inventory availability description. |
| `offers[].refurbished` | Boolean flag indicating whether the offer is for a refurbished unit rather than new condition. |
| `specs[].name` | The label or attribute name of a product specification entry. |
| `specs[].value` | The measured value or description for the corresponding specification entry. |

### Notes

- Requests require either a numeric `product_id` or a valid Tweakers URL matching the pattern `^https?://(?:www\.)?tweakers\.net/pricewatch/[0-9]+`.
- Product IDs can be discovered by querying the [tweakers/search](search.md) API.
- All financial values such as `lowest_price`, `shipping`, and `total_price` are denominated in EUR.
- Merchant review metrics like `shop_rating` and item `condition` can return `null` when not provided by the retailer.
- Data comes from Tweakers Pricewatch and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tweakers/product.json`](../../../catalog/models/tweakers/product.json) · Store page: https://www.sandbase.ai/model/tweakers/product
