# Micro Center US Search Products API: pricing, parameters and code examples

`microcenter/search-products` · data API · Micro Center US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/micro-center-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=microcenter%2Fsearch-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Micro Center products by query or category facet and store ID. Get matching items with current prices, stock counts, and pickup availability.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=microcenter%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=microcenter%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "microcenter/search-products", "query": "rtx 5070", "store_id": "205"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('microcenter/search-products', {'query': 'rtx 5070', 'store_id': '205'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("microcenter/search-products", {
  "query": "rtx 5070",
  "store_id": "205"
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
	result, err := c.Run(ctx, "microcenter/search-products", sandbase.Params{
		"query": "rtx 5070",
		"store_id": "205",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/microcenter/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; default 1. Use next_page from the previous call.  |
| `sort` | string |  | Sort order; default match.  |
| `query` | string |  | Keyword search (Ntt). Optional when category is given.  |
| `category` | string |  | Category facet as the site writes it in fq=category:{Name}\|{id}, e.g. "Graphics Cards\|518" or "Computer Parts\|94".  |
| `per_page` | number |  | Results per page; default 24.  |
| `store_id` | string |  | 3-digit zero-padded store number (045 St. Louis Park, 205 Phoenix, 141 Columbus). Default 029 = Shippable Items (web pricing, no store inventory). list_stores returns the ids. Pattern: ^[0-9]{3}$.  |
| `in_store_only` | boolean |  | true (default): only items in stock at store_id (myStore=true). false: include out-of-stock and not-carried items.  |

## Details

This API searches Micro Center product listings by text query or category facet for a specific store location. It returns matching items with their current price, local inventory count, availability status, and purchase restrictions. A text query or category string is required, along with an optional 3-digit store identifier.

### Use cases

- Check local stock and price for a specific component at a designated store location.
- Discover newly available inventory across an entire hardware category like graphics cards.
- Monitor products that are marked for in-store pickup only versus shippable items.
- Retrieve SKU and product IDs to query detailed specifications through downstream endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/microcenter/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "rtx 5070", "store_id": "205"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Category facet as the site writes it in fq=category:{Name}/{id}, e.g. "Graphics Cards/518" or "Computer Parts/94". |
| `in_store_only` | boolean | No | true (default): only items in stock at store_id (myStore=true). false: include out-of-stock and not-carried items. |
| `page` | number | No | 1-based page; default 1. Use next_page from the previous call. |
| `per_page` | number | No | Results per page; default 24. |
| `query` | string | No | Keyword search (Ntt). Optional when category is given. |
| `sort` | string | No | Sort order; default match. |
| `store_id` | string | No | 3-digit zero-padded store number (045 St. Louis Park, 205 Phoenix, 141 Columbus). Default 029 = Shippable Items (web pricing, no store inventory). list_stores returns the ids. Pattern: ^[0-9]{3}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": null,
  "count": 24,
  "in_store_only": true,
  "next_page": 2,
  "observed_at_ms": 1798477198644,
  "page": 1,
  "per_page": 24,
  "query": "rtx 5070",
  "results": [
    {
      "availability_message": "IN STOCK",
      "brand": "ASUS",
      "category": "Graphics Cards",
      "currency": "USD",
      "image_url": "https://productimages.microcenter.com/0690048_800102.jpg",
      "in_stock": true,
      "inventory_count": 25,
      "member_savings": null,
      "name": "NVIDIA GeForce RTX 5070 Ti PRIME Overclocked Triple Fan 16GB GDDR7 PCIe 5.0 Graphics Card",
      "price": 1379.99,
      "product_id": "690048",
      "purchase_restriction": "In Store Only",
      "sku": "800102",
      "store_name": "Phoenix",
      "url": "https://www.microcenter.com/product/690048/asus-nvidia-geforce-rtx-5070-ti-prime-overclocked-triple-fan-16gb-gddr7-pcie-50-graphics-card"
    }
  ],
  "sort": "match",
  "store_id": "205",
  "total_results": 169,
  "url": "https://www.microcenter.com/search/search_results.aspx?Ntt=rtx+5070&storeid=205&page=1&rpp=24&sortby=match&myStore=true"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_results` | Total number of items matching the query and filter parameters across all pages. |
| `next_page` | Integer index of the next page of results, or null if on the final page. |
| `results[].product_id` | Unique Micro Center product identifier string. |
| `results[].sku` | Six-digit store SKU string assigned to the item. |
| `results[].price` | Current listing price in USD as a floating-point number. |
| `results[].inventory_count` | Number of units currently in stock at the specified store location. |
| `results[].in_stock` | Boolean indicating whether the item is available for purchase at the target store. |
| `results[].purchase_restriction` | Text tag indicating fulfillment limits, such as 'In Store Only'. |

### Notes

- Store IDs must be 3-digit zero-padded numbers (such as '205'); valid store codes can be fetched using [microcenter/list-stores](list-stores.md).
- Category inputs require the full facet string formatted as 'Name|Id' (for example, 'Graphics Cards|518').
- The in_store_only parameter defaults to true, which filters out items that are not carried or out of stock at the chosen store.
- To retrieve full technical specifications or details for a discovered item, pass the product ID to [microcenter/get-product](get-product.md).
- Data comes from Micro Center US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/microcenter/search-products.json`](../../../catalog/models/microcenter/search-products.json) · Store page: https://www.sandbase.ai/model/microcenter/search-products
