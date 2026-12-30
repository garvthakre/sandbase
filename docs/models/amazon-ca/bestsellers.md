# Amazon Canada Bestsellers API: pricing, parameters and code examples

`amazon-ca/bestsellers` · data API · Amazon Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-ca%2Fbestsellers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Ranked popular products in a category; an unknown category slug is not_found.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-ca%2Fbestsellers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-ca%2Fbestsellers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-ca/bestsellers", "category": "hpc"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-ca/bestsellers', {'category': 'hpc'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-ca/bestsellers", {
  "category": "hpc"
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
	result, err := c.Run(ctx, "amazon-ca/bestsellers", sandbase.Params{
		"category": "hpc",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-ca/bestsellers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Listing page 1 or 2 (Amazon renders 100 ranks over two pages). Default 1.  |
| `category` | string | yes | Best Sellers category slug or slug/browse-node path from a www.amazon.ca/gp/bestsellers/... URL, e.g. `hpc`, `electronics`, `kitchen`. Pattern: ^[a-z0-9_-]+(/[a-z0-9_-]+)*$.  |

## Details

This API retrieves ranked best-selling products from Amazon Canada (amazon.ca) category pages. It accepts a category slug or path and an optional page number, returning product details including rank, ASIN, title, price in CAD, and review metrics. Each page returns the 30 server-rendered items available for that section.

### Use cases

- Monitor top-ranking products within a specific Canadian Amazon category over time.
- Track sales rank and pricing changes for competing items in your niche.
- Identify trending products and market leaders in categories like health, electronics, or kitchen.
- Collect ASINs of best-selling items to inspect full product details using [amazon-ca/product](product.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-ca/bestsellers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category": "hpc"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | Yes | Best Sellers category slug or slug/browse-node path from a www.amazon.ca/gp/bestsellers/... URL, e.g. `hpc`, `electronics`, `kitchen`. Pattern: ^[a-z0-9_-]+(/[a-z0-9_-]+)*$. |
| `page` | number | No | Listing page 1 or 2 (Amazon renders 100 ranks over two pages). Default 1. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "hpc",
  "category_title": "Health & Personal Care",
  "count": 30,
  "country": "CA",
  "has_more": true,
  "next_page": 2,
  "observed_at_ms": 1798473957240,
  "page": 1,
  "results": [
    {
      "asin": "B00NTCH52W",
      "image_url": "https://images-na.ssl-images-amazon.com/images/I/81x9-Q9qLfL._AC_UL300_SR300,200_.jpg",
      "price": {
        "amount": 8.5,
        "currency": "CAD",
        "display": "$8.50"
      },
      "rank": 1,
      "rating": 4.6,
      "ratings_count": 292086,
      "title": "Amazon Basics 20-Pack AA Alkaline High-Performance Batteries, 1.5 Volt, 10-Year Shelf Life",
      "url": "https://www.amazon.ca/dp/B00NTCH52W"
    }
  ],
  "url": "https://www.amazon.ca/gp/bestsellers/hpc"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category` | The category slug or browse-node path requested, matching the amazon.ca best-sellers URL structure. |
| `category_title` | The human-readable display name of the best-sellers category. |
| `page` | The current page number of the best-sellers listing, either 1 or 2. |
| `has_more` | Boolean flag indicating whether another page of results is available. |
| `results[].rank` | The sales rank position of the product on the category best-seller list. |
| `results[].asin` | The 10-character Amazon Standard Identification Number identifying the product. |
| `results[].title` | The full title of the product listing. |
| `results[].price.amount` | The current selling price of the item as a numeric value in Canadian dollars. |
| `results[].rating` | The average customer review rating on a scale from 1.0 to 5.0. |
| `results[].ratings_count` | The total number of customer reviews and ratings submitted for the item. |

### Notes

- The category parameter accepts URL slugs such as `hpc`, `electronics`, or nested browse-node paths; invalid categories return a not_found error.
- Pagination supports only `page` 1 (ranks 1–30) and `page` 2 (ranks 51–80); intermediate ranks are loaded client-side on Amazon and are omitted.
- Each response contains up to 30 items per page rather than a full continuous list of 100 ranks.
- You can use the returned `asin` values to query [amazon-ca/product](product.md) or [amazon-ca/offer](offer.md) for detailed product specifications and buy-box offers.
- Data comes from Amazon Canada and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-ca/bestsellers.json`](../../../catalog/models/amazon-ca/bestsellers.json) · Store page: https://www.sandbase.ai/model/amazon-ca/bestsellers
