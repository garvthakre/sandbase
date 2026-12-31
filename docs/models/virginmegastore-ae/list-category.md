# Virgin Megastore UAE Category Products API: pricing, parameters and code examples

`virginmegastore-ae/list-category` · data API · Virgin Megastore UAE · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/virgin-megastore-uae.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=virginmegastore-ae%2Flist-category#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get paginated product listings, metadata, and category breadcrumbs for a category code. Control output with page, page size, and sort parameters.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=virginmegastore-ae%2Flist-category#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=virginmegastore-ae%2Flist-category#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "virginmegastore-ae/list-category", "category_code": "n01030301"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('virginmegastore-ae/list-category', {'category_code': 'n01030301'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("virginmegastore-ae/list-category", {
  "category_code": "n01030301"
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
	result, err := c.Run(ctx, "virginmegastore-ae/list-category", sandbase.Params{
		"category_code": "n01030301",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/virginmegastore-ae/list-category` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `sort` | string |  | Sort.  |
| `page_size` | number |  | Tiles per page (the site's nbResultsPerPage), 1-48.  |
| `category_code` | string | yes | Category code, e.g. `n01030301` (Mobile Cables & Adaptors). Pattern: ^n[0-9]{4,12}$.  |

## Details

The Virgin Megastore UAE List Category API returns paginated product listings, metadata, and category breadcrumbs for a specific category code. It requires a valid `category_code` and accepts optional parameters for pagination and sorting.

### Use cases

- Browse product listings within specific catalog categories like Mobile Cables & Adaptors.
- Sort and rank category merchandise by lowest price, highest price, newest arrivals, or best sellers.
- Extract category navigation hierarchy using the returned breadcrumb paths and parent category codes.
- Monitor inventory counts and pricing discounts across specific electronics or media categories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/virginmegastore-ae/list-category" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category_code": "n01030301"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_code` | string | Yes | Category code, e.g. `n01030301` (Mobile Cables & Adaptors). Pattern: ^n[0-9]{4,12}$. |
| `page` | number | No | Page. |
| `page_size` | number | No | Tiles per page (the site's nbResultsPerPage), 1-48. |
| `sort` | string | No | Sort. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "breadcrumbs": [
    {
      "code": "n010000",
      "name": "Electronics & Accessories",
      "url": "https://www.virginmegastore.ae/en/electronics-accessories/c/n010000"
    }
  ],
  "category_code": "n01030301",
  "category_name": "Mobile Cables & Adaptors",
  "has_next": true,
  "next_page": 2,
  "observed_at_ms": 1798474532496,
  "page": 1,
  "page_size": 48,
  "products": [
    {
      "brand": "POWEROLOGY",
      "code": "1131003",
      "currency": "AED",
      "image": "https://www.virginmegastore.ae/medias/Detail-1131003-main.jpg?context=bWFzdGVyfHJvb3R8MzY4OTB8aW1hZ2UvanBlZ3xhRFUzTDJnM05TOHhNVEEwT0RBd01UUTNNRFE1TkM5RVpYUmh...",
      "name": "Powerology Hub with 4K Hdmi USB 3.0 Pd100W with Type C Cable - Black",
      "position": 1,
      "price_aed": 69,
      "url": "https://www.virginmegastore.ae/en/electronics-accessories/mobiles-accessories/mobile-accessories/mobile-cables-adaptors/powerology-hub-with-4k-hdmi-usb-3-0-p...",
      "was_price_aed": null
    }
  ],
  "sort": "relevance",
  "source_url": "https://www.virginmegastore.ae/en/electronics-accessories/mobiles-accessories/mobile-accessories/mobile-cables-adaptors/c/n01030301?q=%3Apage%3D1%26nbResults...",
  "total_pages": 6,
  "total_results": 281
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category_code` | The unique identifier of the queried category, matching the pattern `^n[0-9]{4,12}$`. |
| `category_name` | The display title of the queried category. |
| `breadcrumbs[].code` | The category code of an ancestor category in the navigation hierarchy. |
| `total_results` | The total count of products available under this category. |
| `products[].code` | The store's unique product SKU identifier. |
| `products[].price_aed` | The current selling price of the product in United Arab Emirates Dirhams (AED). |
| `products[].was_price_aed` | The original selling price in AED before discounts, or null if no discount is applied. |
| `products[].position` | The 1-based display index of the product tile on the current page. |
| `has_next` | Boolean indicating whether additional pages of products exist. |
| `sort` | The active sort key applied to the results, such as `relevance`, `lowest_price`, or `newest`. |

### Notes

- Category codes can be retrieved from category URLs (`/c/{code}`) or from the breadcrumbs in [virginmegastore-ae/get-product](get-product.md).
- Pagination is configured via `page` and `page_size`, with `page_size` supporting between 1 and 48 tiles per request.
- Supported sort values include `relevance`, `newest`, `best_seller`, `lowest_price`, and `highest_price`.
- Data comes from Virgin Megastore UAE and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/virginmegastore-ae/list-category.json`](../../../catalog/models/virginmegastore-ae/list-category.json) · Store page: https://www.sandbase.ai/model/virginmegastore-ae/list-category
