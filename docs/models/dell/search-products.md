# Dell Search Products API: pricing, parameters and code examples

`dell/search-products` · data API · Dell · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dell.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dell%2Fsearch-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Dell storefronts by keyword to retrieve product listings, offer IDs, stock availability, customer ratings, and hardware specifications.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dell%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dell%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dell/search-products", "keyword": "pb16250"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dell/search-products', {'keyword': 'pb16250'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dell/search-products", {
  "keyword": "pb16250"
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
	result, err := c.Run(ctx, "dell/search-products", sandbase.Params{
		"keyword": "pb16250",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dell/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based results page (12 cards per page).  |
| `locale` | string |  | Storefront path segment, {language}-{country} as Dell writes it: en-us (verified), en-uk (verified). Offer ids and prices are storefront-specific. Pattern: ^[a-z]{2}-[a-z]{2}$.  |
| `keyword` | string | yes | Search keyword: a model number (PB16250), a product name (dell pro 16) or a category word.  |

## Details

The Dell Search Products API queries Dell storefronts by keyword, model number, or category to retrieve matched product listings. Each response returns up to 12 product cards per page containing offer IDs, platform codes, pricing, stock availability, ratings, and baseline hardware specifications. The request requires a keyword string, with optional parameters for storefront locale and page number.

### Use cases

- Find an offer ID and platform code for a specific Dell model number to retrieve detailed technical specifications.
- Track stock availability and active deal status across configurations for a given product line.
- Monitor customer ratings and review volume across different Dell hardware models.
- Power storefront search interfaces with product titles, preview images, and core specification bullets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dell/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "pb16250"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | Search keyword: a model number (PB16250), a product name (dell pro 16) or a category word. |
| `locale` | string | No | Storefront path segment, {language}-{country} as Dell writes it: en-us (verified), en-uk (verified). Offer ids and prices are storefront-specific. Pattern: ^[a-z]{2}-[a-z]{2}$. |
| `page` | number | No | 1-based results page (12 cards per page). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 12,
  "keyword": "pb16250",
  "locale": "en-us",
  "next_page": 2,
  "observed_at_ms": 1798474361138,
  "page": 1,
  "products": [
    {
      "currency": "USD",
      "dell_price": 3269,
      "dell_price_text": "$3,269.00",
      "image_url": "https://i.dell.com/is/image/DellContent/content/dam/ss2/product-images/dell-client-products/notebooks/dell-pro-plus/pb16250/media-gallery/notebook-pb16250-nt...",
      "is_deal": false,
      "market_price": null,
      "market_price_text": null,
      "offer_id": "pb16250_so_5",
      "platform_code": "DellProPlus16LaptopPB16250",
      "rating": 4.4,
      "rating_count": 725,
      "savings_text": null,
      "sold_out": false,
      "specs": [
        {
          "label": "Processor",
          "value": "Intel® Core™ Ultra 7 268V, 8 cores"
        }
      ],
      "stock_status": "available",
      "title": "Dell Pro 16 Plus Laptop",
      "url": "https://www.dell.com/en-us/shop/laptop-computers/spd/dellproplus16laptoppb16250/pb16250_so_5"
    }
  ],
  "result_count": 16,
  "total_pages": 2,
  "url": "https://www.dell.com/en-us/shop/search/pb16250?rt=true"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `result_count` | Total number of matching products found across all pages for the search query. |
| `next_page` | The page number for the next set of search results, or null if on the last page. |
| `products[].offer_id` | Storefront-specific identifier for the specific product configuration. |
| `products[].platform_code` | Dell hardware platform identifier associated with the product model line. |
| `products[].dell_price` | Current selling price as an integer or decimal in the storefront currency. |
| `products[].stock_status` | Inventory status string indicating whether the item is available or out of stock. |
| `products[].rating` | Average customer review score on a 5-star scale. |
| `products[].rating_count` | Total count of submitted customer reviews for the product. |
| `products[].specs[].value` | Hardware specification text, such as processor model, operating system, or installed RAM. |

### Notes

- Storefront locales are specified as two-letter language and country pairs (such as `en-us` or `en-uk`), which dictate the returned currency, inventory, and offer IDs.
- Results return up to 12 items per request; use the 1-based `page` parameter to advance until `next_page` is null.
- Pass the retrieved `offer_id` into [dell/tech-specs](tech-specs.md) to access full component breakdowns and technical details.
- Data comes from Dell and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dell/search-products.json`](../../../catalog/models/dell/search-products.json) · Store page: https://www.sandbase.ai/model/dell/search-products
