# Coolblue Netherlands Product API: pricing, parameters and code examples

`coolblue-nl/product` · data API · Coolblue Netherlands · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/coolblue-netherlands.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=coolblue-nl%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get a Coolblue.nl product by product number or URL: name, brand, EUR price and list price, stock state and delivery promise, rating (1-10) and review count, key specs, the full specification table, EAN when published,…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=coolblue-nl%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=coolblue-nl%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "coolblue-nl/product", "product_id": 949371}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('coolblue-nl/product', {'product_id': 949371})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("coolblue-nl/product", {
  "product_id": 949371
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
	result, err := c.Run(ctx, "coolblue-nl/product", sandbase.Params{
		"product_id": 949371,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/coolblue-nl/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | HTTPS coolblue.nl product URL. Supply this or product_id. Pattern: ^https://(?:www\.)?coolblue\.nl/(?:en/)?product/[0-9]+(?:[/?#]\|$).  |
| `product_id` | number |  | Coolblue product number (Artikelnummer), the number after /product/ in its URL.  |

## Details

This API retrieves detailed product information from Coolblue Netherlands, including current pricing, stock availability, specifications, pros, cons, and ratings. It requires either a numeric Coolblue product ID or a complete Coolblue.nl product URL.

### Use cases

- Tracking product stock levels and delivery promises across inventory items.
- Importing structured technical specifications and product descriptions into a catalog.
- Monitoring Coolblue product ratings and total review counts over time.
- Comparing product pros and cons alongside retail pricing in EUR.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/coolblue-nl/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": 949371}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product_id` | number | No | Coolblue product number (Artikelnummer), the number after /product/ in its URL. |
| `url` | string | No | HTTPS coolblue.nl product URL. Supply this or product_id. Pattern: ^https://(?:www\.)?coolblue\.nl/(?:en/)?product/[0-9]+(?:[/?#]/$). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brand": "BlueBuilt",
  "cons": [
    "De kabel werkt alleen vanuit een usb C aansluiting op je laptop of desktop naar DisplayPort, en niet van een DisplayPort poort op je pc naar usb C."
  ],
  "country": "NL",
  "currency": "EUR",
  "delivery_promise": "Op voorraad",
  "description": "Met deze BlueBuilt USB-C naar DisplayPort Kabel 2m sluit je gemakkelijk jouw laptop of pc met usb C ingang aan op de DisplayPort ingang van je monitor of tel...",
  "ean": null,
  "image_url": "https://image.coolblue.nl/500x500/products/2119487",
  "in_stock": true,
  "key_specs": [
    "Usb C (male)"
  ],
  "list_price": null,
  "manufacturer_code": "BBUDC24",
  "name": "BlueBuilt USB-C naar DisplayPort Kabel 2m",
  "observed_at_ms": 1798477281498,
  "price": 30.99,
  "product_id": 949371,
  "product_type": "kabel converter",
  "pros": [
    "Sluit je laptop of pc met usb C ingang aan op een DisplayPort ingang op jouw monitor of televisie."
  ],
  "rating": 8.5,
  "review_count": 4,
  "specifications": [
    {
      "group": "Product",
      "specs": [
        {
          "name": "Artikelnummer",
          "value": "949371"
        }
      ]
    }
  ],
  "stock_status": "OnStock",
  "url": "https://www.coolblue.nl/product/949371/bluebuilt-usb-c-naar-displayport-kabel-2m.html"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `price` | Current selling price of the item in EUR. |
| `in_stock` | Boolean indicating whether the item is currently in stock. |
| `delivery_promise` | Text description of the delivery timeline or stock status in Dutch. |
| `rating` | Average user review rating on a scale from 1 to 10. |
| `review_count` | Total number of user reviews submitted for the product. |
| `pros[]` | List of key advantages and positive attributes highlighted for the product. |
| `cons[]` | List of limitations or disadvantages highlighted for the product. |
| `specifications[].group` | Category header grouping related technical specifications. |
| `specifications[].specs[].name` | Name of an individual product specification attribute. |
| `observed_at_ms` | Epoch timestamp in milliseconds indicating when the product details were captured. |

### Notes

- You must provide either `product_id` (the number after /product/ in the URL) or a full `url` matching the Coolblue product path format.
- Attributes such as `ean` and `list_price` return `null` if the retailer has not published them for the item.
- To look up Coolblue product identifiers or URLs by search query, query the [coolblue-nl/search](search.md) API.
- Data comes from Coolblue Netherlands and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/coolblue-nl/product.json`](../../../catalog/models/coolblue-nl/product.json) · Store page: https://www.sandbase.ai/model/coolblue-nl/product
