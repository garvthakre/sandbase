# Alternate NL Product API: pricing, parameters and code examples

`alternate-nl/product` · data API · Alternate NL · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/alternate-nl.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=alternate-nl%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Details, specs or identifiers (EAN, manufacturer part number) of one product found with search or pasted as an alternate.nl link.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=alternate-nl%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=alternate-nl%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "alternate-nl/product", "article_number": "100070710"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('alternate-nl/product', {'article_number': '100070710'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("alternate-nl/product", {
  "article_number": "100070710"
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
	result, err := c.Run(ctx, "alternate-nl/product", sandbase.Params{
		"article_number": "100070710",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/alternate-nl/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | alternate.nl product URL (https://www.alternate.nl/{Brand}/{slug}/html/product/{article_number}). Supply this or article_number. Pattern: ^https?://(?:www\.)?alternate\.nl/(?:[^?#]*/)?html/product/[0-9]{1,12}(?:[/?#]\|$).  |
| `article_number` | string |  | Alternate article number (Art-Nr.), e.g. 100070710, from a search result or the product page. Pattern: ^\s*[0-9]{1,12}\s*$.  |

## Details

The Alternate NL Product API returns detailed catalog information for a single product listed on alternate.nl. It retrieves specifications, pricing, stock availability, category hierarchy, and product identifiers. Requests require either an Alternate article number or a direct product URL.

### Use cases

- Look up product identifiers like EAN and manufacturer part numbers for catalog matching.
- Monitor real-time EUR pricing and availability status for hardware components.
- Retrieve full technical attribute tables to populate e-commerce specification sheets.
- Inspect review ratings and rating counts after finding items via search.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/alternate-nl/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"article_number": "100070710"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `article_number` | string | No | Alternate article number (Art-Nr.), e.g. 100070710, from a search result or the product page. Pattern: ^\s*[0-9]{1,12}\s*$. |
| `url` | string | No | alternate.nl product URL (https://www.alternate.nl/{Brand}/{slug}/html/product/{article_number}). Supply this or article_number. Pattern: ^https?://(?:www\.)?alternate\.nl/(?:[^?#]*/)?html/product/[0-9]{1,12}(?:[/?#]/$). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "article_number": "100070710",
  "availability": "InStock",
  "brand": "Kingston",
  "categories": [
    "Hardware"
  ],
  "category": "SSD",
  "country": "NL",
  "currency": "EUR",
  "delivery_text": null,
  "description": "De Kingston NV3 PCIe 4.0 NVMe SSD met een capaciteit van 1 TB is een opslagoplossing van de volgende generatie, voorzien van een Gen 4x4 NVMe-controller die ...",
  "ean": "0740617344790",
  "image_url": "https://www.alternate.nl/p/600x600/0/1/Kingston_NV3_1_TB_SSD@@100070710_30.jpg",
  "in_stock": true,
  "language": "nl",
  "list_price": null,
  "manufacturer_part_number": "SNV3S/1000G",
  "name": "NV3 1 TB SSD",
  "observed_at_ms": 1798477581569,
  "price": 145.9,
  "rating": 5,
  "rating_count": 13,
  "specs": [
    {
      "name": "Type",
      "value": "SSD"
    }
  ],
  "stock_text": "Op voorraad",
  "subtitle": "SNV3S/1000G, PCIe 4.0 x4, NVMe, M.2 2280",
  "url": "https://www.alternate.nl/Kingston/NV3-1-TB-SSD/html/product/100070710"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `article_number` | The unique Alternate catalog identifier for the item as a string. |
| `price` | The current selling price of the item expressed as a number in EUR. |
| `in_stock` | Boolean indicator showing true if the product is currently in stock. |
| `ean` | The standard European Article Number / GTIN barcode string for the product. |
| `manufacturer_part_number` | The manufacturer's hardware model code or part number string. |
| `specs[].name` | The name of a technical specification field from the product specifications table. |
| `specs[].value` | The corresponding value for the technical specification property. |
| `categories[]` | Ordered list of category breadcrumb names from top-level to specific department. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the product details were captured. |

### Notes

- Supply either `article_number` (a 1 to 12 digit string) or a canonical `url` matching the alternate.nl product format.
- Values like `list_price` and `delivery_text` return `null` when a strikethrough price or special shipping message is not applicable.
- Product IDs can be discovered by querying the [alternate-nl/search](search.md) endpoint prior to fetching full details.
- Data comes from Alternate NL and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/alternate-nl/product.json`](../../../catalog/models/alternate-nl/product.json) · Store page: https://www.sandbase.ai/model/alternate-nl/product
