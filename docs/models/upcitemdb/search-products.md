# UPCitemdb Keyword Product Search API: pricing, parameters and code examples

`upcitemdb/search-products` · data API · UPCitemdb · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/upcitemdb.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=upcitemdb%2Fsearch-products#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding UPC/EAN barcodes and price ranges for products matching a keyword or brand.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=upcitemdb%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=upcitemdb%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "upcitemdb/search-products", "query": "sony headphones"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('upcitemdb/search-products', {'query': 'sony headphones'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("upcitemdb/search-products", {
  "query": "sony headphones"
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
	result, err := c.Run(ctx, "upcitemdb/search-products", sandbase.Params{
		"query": "sony headphones",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/upcitemdb/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `brand` | string |  | Optional brand filter.  |
| `query` | string | yes | Product search keyword.  |
| `offset` | number |  | Result offset (default 0).  |
| `category` | string |  | Optional category filter.  |
| `match_mode` | number |  | 0 for loose match (default), 1 for strict match.  |

## Details

This API searches the UPCitemdb product catalog using keywords, with optional filters for brand and category. It returns matching product records containing UPC and EAN barcodes, brand names, model numbers, and recorded price ranges. A search string is required, while match modes and offsets can be configured for result precision and pagination.

### Use cases

- Look up UPC or EAN barcodes for products using keyword text searches.
- Retrieve historical low and high price ranges for specific product models.
- Filter and discover product listings by brand name and product category.
- Power search autocomplete or product catalog matching in e-commerce applications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/upcitemdb/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "sony headphones"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `brand` | string | No | Optional brand filter. |
| `category` | string | No | Optional category filter. |
| `match_mode` | number | No | 0 for loose match (default), 1 for strict match. |
| `offset` | number | No | Result offset (default 0). |
| `query` | string | Yes | Product search keyword. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "brand": "Sony Audio/Video",
      "category": "Electronics > Audio > Audio Components > Headphones & Headsets > Headphones",
      "ean": "0027242732131",
      "highest_recorded_price": 75.48,
      "lowest_recorded_price": 3.99,
      "model": "MDR222KDBLK",
      "offers_count": 22,
      "title": "Sony MDR222KD Headphones For Children",
      "upc": "027242732131"
    }
  ],
  "offset": 0,
  "query": "sony headphones",
  "returned": 5,
  "total": 40080,
  "url": "https://api.upcitemdb.com/prod/trial/search?s=sony+headphones&match_mode=0&type=product"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of products in the database that match the search criteria. |
| `returned` | Number of product items returned in the current response page. |
| `offset` | Pagination index indicating the number of items skipped before the current batch. |
| `items[].title` | Full descriptive title of the product item. |
| `items[].upc` | 12-digit Universal Product Code standard barcode string. |
| `items[].ean` | 13-digit European Article Number standard barcode string. |
| `items[].brand` | Brand or manufacturer associated with the product. |
| `items[].category` | Hierarchical category taxonomy path separated by ' > ' symbols. |
| `items[].model` | Manufacturer model number or alphanumeric identifier. |
| `items[].lowest_recorded_price` | Lowest recorded market price for the item as a decimal number. |

### Notes

- Pagination is controlled using the `offset` parameter, which shifts the starting index of returned results.
- The `match_mode` parameter accepts `0` for loose keyword matching or `1` for strict matching.
- If you already have a product barcode and require detailed specs or direct retailer offers, use [upcitemdb/lookup-upc](lookup-upc.md).
- Data comes from UPCitemdb and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/upcitemdb/search-products.json`](../../../catalog/models/upcitemdb/search-products.json) · Store page: https://www.sandbase.ai/model/upcitemdb/search-products
