# Media Expert Product API: pricing, parameters and code examples

`mediaexpert-pl/product` · data API · Media Expert · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/media-expert.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mediaexpert-pl%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Price, availability and specs for a mediaexpert.pl product URL, pasted or taken from `category` items.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mediaexpert-pl%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mediaexpert-pl%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mediaexpert-pl/product", "url": "https://www.mediaexpert.pl/smartfony-i-zegarki/smartfony/smartfon-apple-iphone-16-5g-black-128gb"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mediaexpert-pl/product', {'url': 'https://www.mediaexpert.pl/smartfony-i-zegarki/smartfony/smartfon-apple-iphone-16-5g-black-128gb'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mediaexpert-pl/product", {
  "url": "https://www.mediaexpert.pl/smartfony-i-zegarki/smartfony/smartfon-apple-iphone-16-5g-black-128gb"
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
	result, err := c.Run(ctx, "mediaexpert-pl/product", sandbase.Params{
		"url": "https://www.mediaexpert.pl/smartfony-i-zegarki/smartfony/smartfon-apple-iphone-16-5g-black-128gb",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mediaexpert-pl/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | A mediaexpert.pl product page URL, e.g. https://www.mediaexpert.pl/smartfony-i-zegarki/smartfony/smartfon-apple-iphone-16-5g-black-128gb. Query strings are ignored.  |

## Details

This API retrieves product details from a specific mediaexpert.pl product page URL. It returns product identifiers like SKU and EAN, current and historical PLN pricing, stock status, ratings, images, and technical specifications. The only required input is the full product URL.

### Use cases

- Monitor PLN price changes, promotional discount codes, and 30-day lowest prices for specific consumer electronics.
- Check whether an item is orderable online or restricted to in-store pickup across Media Expert locations.
- Extract structured technical specifications and image URLs to catalog new retail hardware.
- Track customer review averages and ratings counts over time for target products.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mediaexpert-pl/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.mediaexpert.pl/smartfony-i-zegarki/smartfony/smartfon-apple-iphone-16-5g-black-128gb"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | A mediaexpert.pl product page URL, e.g. https://www.mediaexpert.pl/smartfony-i-zegarki/smartfony/smartfon-apple-iphone-16-5g-black-128gb. Query strings are ignored. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "availability": {
    "in_store": true,
    "label": "Produkt tylko w sklepie",
    "orderable": true,
    "status": "shops_only"
  },
  "brand": "APPLE",
  "category_path": [
    {
      "name": "Smartfony i zegarki",
      "url": "https://www.mediaexpert.pl/smartfony-i-zegarki"
    }
  ],
  "country": "PL",
  "ean": "0195949821844",
  "images": [
    "https://www.mediaexpert.pl/media/cache/resolve/gallery/images/69/6960784/iPhone_16_Black_PDP_Image_Position_1__pl-PL.jpg"
  ],
  "model": "IPHONE 16",
  "name": "Smartfon APPLE iPhone 16 5G 128GB 6.1\" Czarny",
  "observed_at_ms": 1798477317564,
  "offer_id": "72293",
  "outlet": false,
  "price": {
    "currency": "PLN",
    "current": 3999.99,
    "list": null,
    "lowest_30_days": 3497.98,
    "with_code": {
      "code": "RS2412-281226",
      "price": 3497.97,
      "valid_until": "2026-12-28T23:59:00+01:00"
    }
  },
  "product_id": "6960786",
  "rating": {
    "average": 4.7,
    "count": 135
  },
  "seller": {
    "id": "0",
    "name": "Media Expert"
  },
  "sku": "2030342",
  "specifications": [
    {
      "group": "Aparat",
      "name": "Aparat fotograficzny tylny",
      "value": "Tak"
    }
  ],
  "url": "https://www.mediaexpert.pl/smartfony-i-zegarki/smartfony/smartfon-apple-iphone-16-5g-black-128gb"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `sku` | The internal trade index or SKU assigned to the product by Media Expert. |
| `ean` | The European Article Number barcode string for the item. |
| `price.current` | The current selling price formatted as a decimal number in PLN. |
| `price.lowest_30_days` | The lowest price recorded for this product in the prior 30 days, in PLN. |
| `price.with_code` | Details of any active discount code, including the promotional code string, discounted price in PLN, and expiration timestamp. |
| `availability.status` | The item's inventory availability state, such as 'shops_only'. |
| `outlet` | A boolean indicating whether the listed item is an outlet or refurbished product. |
| `specifications[]` | An array of product specifications grouped by category, containing the group, feature name, and value. |
| `category_path[]` | The hierarchical category trail containing the category name and its mediaexpert.pl URL. |
| `rating.average` | The average review score out of 5 based on customer ratings. |

### Notes

- Requires a canonical mediaexpert.pl product URL; any query strings passed in the `url` parameter are ignored.
- Direct lookups by SKU or internal ID are not supported.
- Product URLs can be collected from category listing pages using the [mediaexpert-pl/category](category.md) API.
- Data comes from Media Expert and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mediaexpert-pl/product.json`](../../../catalog/models/mediaexpert-pl/product.json) · Store page: https://www.sandbase.ai/model/mediaexpert-pl/product
