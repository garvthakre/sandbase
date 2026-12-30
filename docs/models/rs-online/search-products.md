# RS Components products Search Products API: pricing, parameters and code examples

`rs-online/search-products` · data API · RS Components products · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/rs-components-products.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rs-online%2Fsearch-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find RS products or map a manufacturer part number to an RS stock number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rs-online%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rs-online%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rs-online/search-products", "query": "arduino uno"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rs-online/search-products', {'query': 'arduino uno'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rs-online/search-products", {
  "query": "arduino uno"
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
	result, err := c.Run(ctx, "rs-online/search-products", sandbase.Params{
		"query": "arduino uno",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rs-online/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted https://<country>.rs-online.com/web/c/?searchTerm=... URL; its searchTerm and storefront are used.  |
| `page` | number |  | Page number, from 1. Default 1.  |
| `query` | string |  | Keywords, a manufacturer part number or an RS stock number, e.g. 'arduino uno', 'A000066', '715-4081'.  |
| `country` | string |  | RS storefront country (ISO code; UK is accepted for GB). Default GB. Prices, currency, stock and language follow the storefront.  |
| `page_size` | number |  | Results per page. Default 20.  |

## Details

This API searches an RS Components storefront by keyword, manufacturer part number, or RS stock number and returns a paginated list of matching items. Each record includes product identifiers, brand, category, unit price, stock status, and image links. Queries accept either raw search text or an existing RS search URL, alongside optional parameters for country storefront, page number, and page size.

### Use cases

- Map manufacturer part numbers (MPNs) to corresponding RS stock numbers for catalog indexing.
- Locate electronic components and industrial hardware by keyword to compare basic pricing.
- Check general item availability and stock status across different localized RS storefronts.
- Retrieve product IDs to fetch technical specifications, volume price breaks, and datasheets from detailed product endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rs-online/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "arduino uno"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | RS storefront country (ISO code; UK is accepted for GB). Default GB. Prices, currency, stock and language follow the storefront. |
| `page` | number | No | Page number, from 1. Default 1. |
| `page_size` | number | No | Results per page. Default 20. |
| `query` | string | No | Keywords, a manufacturer part number or an RS stock number, e.g. 'arduino uno', 'A000066', '715-4081'. |
| `url` | string | No | A pasted https://<country>.rs-online.com/web/c/?searchTerm=... URL; its searchTerm and storefront are used. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "country": "GB",
  "currency": "GBP",
  "items": [
    {
      "brand": "Arduino",
      "category": "Arduino",
      "display_price": "£20.73",
      "id": "7154081",
      "image_url": "https://media.rs-online.com/t_large/F7154081-01.jpg",
      "minimum_quantity": 1,
      "mpn": "A000066",
      "pack_size": 1,
      "price": 20.73,
      "stock_number": "715-4081",
      "stock_status": "IN_STOCK",
      "title": "Arduino UNO Rev 3",
      "unit_priced": false,
      "url": "https://uk.rs-online.com/web/p/arduino/7154081"
    }
  ],
  "last_page": 15,
  "next_page": 2,
  "observed_at_ms": 1798477396712,
  "page": 1,
  "page_size": 20,
  "query": "arduino uno",
  "spell_corrected_query": null,
  "total": 281
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].id` | Internal product identifier used to look up full specifications and stock quantity. |
| `items[].stock_number` | Standard hyphenated RS stock number assigned to the product. |
| `items[].mpn` | Manufacturer part number designated by the product brand. |
| `items[].price` | Base unit price of the item as a float, denominated in the storefront currency. |
| `currency` | Three-letter ISO currency code used for all pricing in the response. |
| `items[].stock_status` | Current product availability status, such as IN_STOCK. |
| `next_page` | Integer page number to request for the next batch of results, or null if on the last page. |
| `total` | Total number of products matching the search criteria across all pages. |

### Notes

- Search using either the `query` string (keyword, MPN, or stock number) or a full RS search `url`.
- Results paginate via `page` and `page_size`, with page sizes typically accepting 20, 50, or 100 items.
- Setting the `country` parameter (default GB) determines the storefront language, currency, and local stock indicators.
- Pass `items[].id` to [rs-online/get-product](get-product.md) to obtain exact stock quantities, tiered price breaks, and datasheet links.
- Data comes from RS Components products and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rs-online/search-products.json`](../../../catalog/models/rs-online/search-products.json) · Store page: https://www.sandbase.ai/model/rs-online/search-products
