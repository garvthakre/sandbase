# MediaMarkt Netherlands Product API: pricing, parameters and code examples

`mediamarkt-nl/product` · data API · MediaMarkt Netherlands · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mediamarkt-netherlands.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mediamarkt-nl%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Details, specs and EAN for an article number from `search` or a pasted mediamarkt.nl product URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mediamarkt-nl%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mediamarkt-nl%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mediamarkt-nl/product", "product_id": "1751313"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mediamarkt-nl/product', {'product_id': '1751313'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mediamarkt-nl/product", {
  "product_id": "1751313"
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
	result, err := c.Run(ctx, "mediamarkt-nl/product", sandbase.Params{
		"product_id": "1751313",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mediamarkt-nl/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a mediamarkt.nl product page URL, e.g. https://www.mediamarkt.nl/nl/product/_sony-wh-ch720n-hoofdtelefoon-zwart-1751313.html.  |
| `product_id` | string |  | MediaMarkt article number, e.g. `1751313` (the number at the end of the product URL). Pattern: ^\s*[0-9]{1,12}\s*$.  |

## Details

The MediaMarkt Netherlands Product API retrieves structured product details from a single mediamarkt.nl product page. It accepts either a MediaMarkt article number or a full product URL as input. The returned data includes pricing in EUR, brand, EAN, availability statuses, full technical specifications, and image URLs.

### Use cases

- Look up complete technical specifications and EAN codes for product IDs discovered through [mediamarkt-nl/search](search.md).
- Monitor current retail prices and strike-through discount prices for specific electronics on MediaMarkt Netherlands.
- Verify online delivery windows and in-store pickup availability for inventory tracking.
- Extract customer review ratings and review counts to track consumer sentiment.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mediamarkt-nl/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": "1751313"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product_id` | string | No | MediaMarkt article number, e.g. `1751313` (the number at the end of the product URL). Pattern: ^\s*[0-9]{1,12}\s*$. |
| `url` | string | No | Alternatively a mediamarkt.nl product page URL, e.g. https://www.mediamarkt.nl/nl/product/_sony-wh-ch720n-hoofdtelefoon-zwart-1751313.html. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "badges": [
    "Gratis Storytel Unlimited + winactie"
  ],
  "brand": "SONY",
  "category_path": [
    {
      "id": "CAT_NL_MM_1815",
      "name": "Audio"
    }
  ],
  "country": "NL",
  "currency": "EUR",
  "delivery": {
    "available": true,
    "display_status": "AVAILABLE",
    "earliest": "2026-12-29T07:00:00.000Z",
    "latest": "2026-12-29T19:00:00.000Z",
    "status": "AVAILABLE_ON_NEXT_DAY"
  },
  "ean": "4548736142428",
  "image": "https://assets.mmsrg.com/isr/166325/c1/-/ASSET_MMS_102476726",
  "images": [
    "https://assets.mmsrg.com/isr/166325/c1/-/ASSET_MMS_102476726"
  ],
  "kind_of_product": "HEADPHONES",
  "marketplace": false,
  "marketplace_seller": null,
  "name": "SONY WH-CH720N Over-ear Bedrade hoofdtelefoon Met Noise-cancelling Zwart",
  "observed_at_ms": 1798477470373,
  "online_status": "AVAILABLE",
  "pickup": {
    "available": true,
    "display_status": "PARTIALLY_AVAILABLE",
    "status": "NO_STORE_SELECTED"
  },
  "price": 67.99,
  "product_id": "1751313",
  "rating": {
    "count": 972,
    "scale": 5,
    "score": 4.57
  },
  "specs": [
    {
      "group": "Technische eigenschappen",
      "id": "PROD_FEAT_10990",
      "name": "Producttype",
      "unit": null,
      "value": "Bedrade hoofdtelefoon"
    }
  ],
  "strike_price": null,
  "strike_price_type": null,
  "url": "https://www.mediamarkt.nl/nl/product/_sony-wh-ch720n-hoofdtelefoon-zwart-1751313.html"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product_id` | The internal MediaMarkt article number, consisting of up to 12 digits. |
| `ean` | The European Article Number barcode for the item as a string. |
| `price` | The current selling price of the product denominated in EUR. |
| `strike_price` | The previous or recommended retail price before discounts, or null if no discount applies. |
| `delivery.available` | Boolean flag indicating whether the item can be delivered to an address. |
| `rating.score` | The average user review score, evaluated on a scale up to the number defined in rating.scale. |
| `marketplace` | Boolean flag indicating whether the product is sold by a third-party marketplace seller. |
| `specs[].name` | The label or attribute name of a specific technical feature. |
| `specs[].value` | The recorded attribute value corresponding to the specification feature name. |
| `category_path[].name` | The name of a taxonomy node showing the hierarchical category breadcrumb. |

### Notes

- Requests require either a numeric `product_id` (1 to 12 digits) or a full mediamarkt.nl `url`.
- To obtain article numbers across product categories or search queries, query [mediamarkt-nl/search](search.md).
- The `marketplace_seller` field will evaluate to null when the item is fulfilled directly by MediaMarkt rather than a third-party vendor.
- Data comes from MediaMarkt Netherlands and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mediamarkt-nl/product.json`](../../../catalog/models/mediamarkt-nl/product.json) · Store page: https://www.sandbase.ai/model/mediamarkt-nl/product
