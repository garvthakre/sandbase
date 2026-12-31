# Brooks Running Product Catalog API: pricing, parameters and code examples

`brooksrunning/list-products` · data API · Brooks Running · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/brooks-running.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=brooksrunning%2Flist-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Enumerate the whole US catalog (a few hundred masters) to feed product_detail; use search_products or browse_category for relevance-ranked subsets.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=brooksrunning%2Flist-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=brooksrunning%2Flist-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "brooksrunning/list-products"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('brooksrunning/list-products', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("brooksrunning/list-products", {});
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
	result, err := c.Run(ctx, "brooksrunning/list-products", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/brooksrunning/list-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `offset` | number |  | Offset.  |

## Details

Returns all master product records from the Brooks Running US product sitemap, including product IDs, URL slugs, and modification timestamps. It accepts optional numeric limit and offset parameters to page through the full catalog.

### Use cases

- Seed an internal database with all Brooks Running US product IDs and canonical URLs.
- Identify recently updated master products by comparing the lastmod timestamp against previously synced records.
- Collect complete product ID lists to iterate through [brooksrunning/product-detail](product-detail.md).
- Monitor catalog expansion or item removals across the US store over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/brooksrunning/list-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `offset` | number | No | Offset. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "limit": 100,
  "locale": "en_us",
  "next_offset": 100,
  "observed_at_ms": 1798474498242,
  "offset": 0,
  "products": [
    {
      "category_path": "featured/unisex-running-shoes",
      "lastmod": "2026-12-27T22:31:16+00:00",
      "pid": "100038",
      "slug": "draft-xc-spikeless",
      "url": "https://www.brooksrunning.com/en_us/featured/unisex-running-shoes/draft-xc-spikeless/100038.html"
    }
  ],
  "sitemap_url": "https://www.brooksrunning.com/en_us/sitemap_0-product.xml",
  "total": 232
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of product items returned in the current page. |
| `next_offset` | The offset value to provide in the next request to fetch the subsequent page of products. |
| `total` | The total number of master products currently listed in the sitemap. |
| `products[].pid` | The master product identifier string. |
| `products[].slug` | The URL slug identifying the product name. |
| `products[].category_path` | The category hierarchy path segment associated with the product URL. |
| `products[].lastmod` | The ISO 8601 timestamp with UTC offset indicating when the sitemap entry was last updated. |
| `products[].url` | The complete canonical product detail URL on the Brooks Running US site. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the sitemap snapshot was gathered. |

### Notes

- Pagination is controlled using the `offset` and `limit` query parameters, with `next_offset` indicating the offset for the next page.
- This endpoint lists raw master catalog items; use [brooksrunning/search-products](search-products.md) or [brooksrunning/browse-category](browse-category.md) for relevance-ranked or filtered subsets.
- Once product IDs (`pid`) are retrieved, detailed attributes and variants can be fetched with [brooksrunning/product-detail](product-detail.md).
- Data comes from Brooks Running and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/brooksrunning/list-products.json`](../../../catalog/models/brooksrunning/list-products.json) · Store page: https://www.sandbase.ai/model/brooksrunning/list-products
