# Trader Joe's Product Search API: pricing, parameters and code examples

`traderjoes/search` · data API · Trader Joe's · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/trader-joe-s.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=traderjoes%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Trader Joe's products available at one store by keyword: SKU, title, shelf price (USD), pack size, availability flag, category path and image.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=traderjoes%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=traderjoes%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "traderjoes/search", "query": "cheese"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('traderjoes/search', {'query': 'cheese'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("traderjoes/search", {
  "query": "cheese"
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
	result, err := c.Run(ctx, "traderjoes/search", sandbase.Params{
		"query": "cheese",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/traderjoes/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `query` | string | yes | Keyword search, e.g. an item name or category word.  |
| `page_size` | number |  | Page size.  |
| `store_code` | string |  | Trader Joe's store code from stores. Pattern: ^[0-9]{1,5}$.  |

## Details

The Trader Joe's Search API returns matching products available at a specific store location by search query. It requires a text query and accepts an optional store code along with pagination parameters. Each result includes product identifiers, pricing in USD, packaging sizes, availability flags, and category metadata.

### Use cases

- Find in-stock inventory and current shelf prices for specific food items at a local store.
- Retrieve Trader Joe's product SKUs to query detailed item information via the product endpoint.
- Build a grocery comparison tool that tracks category-level pricing across retail chains.
- Catalog product pack sizes, units of measure, and imagery for dietary or recipe applications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/traderjoes/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "cheese"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page. |
| `page_size` | number | No | Page size. |
| `query` | string | Yes | Keyword search, e.g. an item name or category word. |
| `store_code` | string | No | Trader Joe's store code from stores. Pattern: ^[0-9]{1,5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chain": "trader-joes",
  "count": 24,
  "has_next": true,
  "next_page": 2,
  "observed_at_ms": 1798474233797,
  "page": 1,
  "page_size": 24,
  "products": [
    {
      "available": true,
      "categories": [
        "Products"
      ],
      "currency": "USD",
      "fun_tags": [
        "Brunch All Day"
      ],
      "image_url": "https://www.traderjoes.com/content/dam/trjo/products/m20204/12491.png",
      "is_new": false,
      "name": "CREAM CHEESE BRICK",
      "price": 1.99,
      "promotion": null,
      "size": 8,
      "size_unit": "Oz",
      "sku": "012491",
      "title": "Cream Cheese",
      "url": "https://www.traderjoes.com/home/products/pdp/cream-cheese-brick-012491"
    }
  ],
  "query": "cheese",
  "source_url": "https://www.traderjoes.com/home/search?q=cheese&section=products&global=yes",
  "store_code": "701",
  "total_count": 267,
  "total_pages": 12
}
```

### Response fields

| Field | Meaning |
|---|---|
| `products[].sku` | Unique product SKU identifier as a numeric string. |
| `products[].title` | Customer-facing display title of the product. |
| `products[].price` | Shelf price of the item as a float in the currency specified by currency (USD). |
| `products[].available` | Boolean indicating whether the item is currently available at the specified store. |
| `products[].size` | Numeric package size quantity. |
| `products[].size_unit` | Unit of measurement for the package size, such as 'Oz'. |
| `products[].categories[]` | Ordered hierarchical category breadcrumb strings for the product. |
| `products[].image_url` | Direct URL to the product's packaging or item image. |
| `total_count` | Total number of products matching the query across all pages. |
| `next_page` | Page number for the next set of results, or null if on the last page. |

### Notes

- The store_code parameter accepts a 1- to 5-digit string and defaults to '701' (Los Angeles - Hyperion) if omitted; valid codes can be obtained from [traderjoes/stores](stores.md).
- Pagination is controlled using the page and page_size request parameters, with has_next and next_page indicating further availability.
- Individual product SKUs returned in the search results can be inspected in detail using [traderjoes/product](product.md).
- Data comes from Trader Joe's and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/traderjoes/search.json`](../../../catalog/models/traderjoes/search.json) · Store page: https://www.sandbase.ai/model/traderjoes/search
