# Megekko Product API: pricing, parameters and code examples

`megekko-nl/product` · data API · Megekko · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/megekko.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=megekko-nl%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Reading one Megekko product after search, or from a pasted megekko.nl/product/ URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=megekko-nl%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=megekko-nl%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "megekko-nl/product", "product_id": "293095"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('megekko-nl/product', {'product_id': '293095'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("megekko-nl/product", {
  "product_id": "293095"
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
	result, err := c.Run(ctx, "megekko-nl/product", sandbase.Params{
		"product_id": "293095",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/megekko-nl/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | megekko.nl product URL, e.g. https://www.megekko.nl/product/5093/293095/SSD-M-2/Samsung-990-PRO-1TB-M-2-SSD. Supply this or product_id. Pattern: ^https?://(?:www\.)?megekko\.nl/product/(?:[0-9]+/)?[0-9]+(?:[/?#]\|$).  |
| `product_id` | string |  | Megekko article number, e.g. 293095 (the product_id from search). Pattern: ^[0-9]{1,10}$.  |

## Details

This API retrieves comprehensive product information from Megekko, including item names, identifiers, full technical specifications, and current stock status. It requires either a numeric Megekko article number or a complete Megekko product page URL.

### Use cases

- Fetching full technical specifications and EAN codes to enrich an e-commerce catalog.
- Checking current stock availability and delivery lead times for specific hardware components.
- Retrieving detailed product data for items found via the megekko-nl/search API.
- Monitoring item selling prices and reference prices over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/megekko-nl/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": "293095"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product_id` | string | No | Megekko article number, e.g. 293095 (the product_id from search). Pattern: ^[0-9]{1,10}$. |
| `url` | string | No | megekko.nl product URL, e.g. https://www.megekko.nl/product/5093/293095/SSD-M-2/Samsung-990-PRO-1TB-M-2-SSD. Supply this or product_id. Pattern: ^https?://(?:www\.)?megekko\.nl/product/(?:[0-9]+/)?[0-9]+(?:[/?#]/$). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "availability": "InStock",
  "brand": "Samsung",
  "category_path": [
    "Computer"
  ],
  "country": "NL",
  "currency": "EUR",
  "delivery_text": "1 dag (dinsdag)",
  "description": "De Samsung 990 PRO 1TB M.2 SSD is een krachtige en snelle SSD die gebruik maakt van NVMe PCIe 4.0 technologie. Met een maximale leessnelheid van 7450 MB/s en...",
  "ean": "8806094215021",
  "for_sale": true,
  "images": [
    "https://www.megekko.nl/productimg/293095/nw/1_Samsung-990-PRO-1TB-M-2-SSD.jpg"
  ],
  "in_stock": true,
  "language": "nl",
  "manufacturer_part_number": "MZ-V9P1T0BW",
  "name": "Samsung 990 PRO 1TB M.2 SSD",
  "observed_at_ms": 1798477451696,
  "price": {
    "amount": 239.9,
    "currency": "EUR"
  },
  "product_id": "293095",
  "rating": {
    "average": 4.9,
    "review_count": 5,
    "reviews_shown": 5,
    "scale": 5
  },
  "reference_price": null,
  "specs": [
    {
      "group": "Beveiliging",
      "name": "Ondersteunde beveiligingsalgoritmen",
      "value": "256-bit AES"
    }
  ],
  "stock_text": "Uit eigen voorraad leverbaar. Levertijd: 1 dag (dinsdag)",
  "url": "https://www.megekko.nl/product/5093/293095/SSD-M-2/Samsung-990-PRO-1TB-M-2-SSD"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product_id` | The Megekko article identifier as a numeric string. |
| `ean` | The 13-digit European Article Number barcode for the item. |
| `price.amount` | The current selling price of the item in EUR. |
| `in_stock` | Boolean indicating whether the item is currently available in stock. |
| `category_path[]` | List of category names representing the site hierarchy from top-level to specific department. |
| `specs[].group` | The specification category or grouping header. |
| `specs[].name` | The label of the individual technical specification property. |
| `specs[].value` | The value corresponding to the specification property. |
| `rating.average` | The average customer review rating on a scale of 1 to 5. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the product data was retrieved. |

### Notes

- You must provide either `product_id` (a 1 to 10 digit string) or a valid `url` starting with megekko.nl/product/.
- To look up product identifiers or URLs using text queries, use the [megekko-nl/search](search.md) API.
- The `reference_price` field may be null if no previous or suggested retail price is displayed on the product page.
- Data comes from Megekko and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/megekko-nl/product.json`](../../../catalog/models/megekko-nl/product.json) · Store page: https://www.sandbase.ai/model/megekko-nl/product
