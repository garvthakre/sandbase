# Logitech Hardware Catalog List Category Products API: pricing, parameters and code examples

`logitech/list-category-products` · data API · Logitech Hardware Catalog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/logitech-hardware-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=logitech%2Flist-category-products#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Retrieving the ordered list of Logitech product slugs and URLs in a category like mice, keyboards, or webcams.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=logitech%2Flist-category-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=logitech%2Flist-category-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "logitech/list-category-products", "category": "mice"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('logitech/list-category-products', {'category': 'mice'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("logitech/list-category-products", {
  "category": "mice"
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
	result, err := c.Run(ctx, "logitech/list-category-products", sandbase.Params{
		"category": "mice",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/logitech/list-category-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum products to return (default 25).  |
| `query` | string |  | Optional substring filter on product slug or URL.  |
| `category` | string | yes | Category slug (e.g. mice, keyboards, webcams, headsets, speakers).  |

## Details

This API returns an ordered list of product slugs and URLs from a specific Logitech store category. It requires a category slug, such as mice or keyboards, and supports optional parameters to limit result counts or filter by keywords.

### Use cases

- Collecting product slugs across hardware categories to feed into detail-fetching pipelines.
- Auditing current product catalog rankings and display positions within a specific category.
- Filtering for specific model variations within a category using substring queries.
- Mapping public shop URLs for catalog pages and hardware lines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/logitech/list-category-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category": "mice"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | Yes | Category slug (e.g. mice, keyboards, webcams, headsets, speakers). |
| `limit` | number | No | Maximum products to return (default 25). |
| `query` | string | No | Optional substring filter on product slug or URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "mice",
  "collection_name": "Computer Mice - Wireless Mouse, Bluetooth, Wired | Logitech",
  "description": "Shop Wireless and Wired Mice. Visit Logitech to find the perfect wireless or wired computer mice to enhance your productivity or unleash your creativity.",
  "matched": 18,
  "products": [
    {
      "position": 1,
      "slug": "mobi-fold-mouse",
      "url": "https://www.logitech.com/en-us/shop/p/mobi-fold-mouse"
    }
  ],
  "returned": 18,
  "total_items": 66,
  "url": "https://www.logitech.com/en-us/shop/c/mice"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category` | The category slug queried in the request. |
| `collection_name` | Title of the category page. |
| `description` | Summary description text for the category. |
| `matched` | Total number of products in the category that matched any applied query filter. |
| `products` | Array of product records found in the category. |
| `products[].position` | 1-based integer representing the product display order in the category. |
| `products[].slug` | Unique product identifier string used in product URLs. |
| `products[].url` | Canonical web address for the product page. |
| `returned` | Number of product items returned in this response. |
| `total_items` | Total count of items available in the category collection. |

### Notes

- The `limit` parameter defaults to 25 if not explicitly provided in the request.
- The `query` parameter filters products by performing a substring match against the product slug or URL.
- You can pass the returned `slug` values into [logitech/get-product](get-product.md) to retrieve full product details.
- To find valid category slugs, query [logitech/list-categories](list-categories.md).
- Data comes from Logitech Hardware Catalog and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/logitech/list-category-products.json`](../../../catalog/models/logitech/list-category-products.json) · Store page: https://www.sandbase.ai/model/logitech/list-category-products
