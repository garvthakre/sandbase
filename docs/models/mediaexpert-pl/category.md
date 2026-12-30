# Media Expert Category API: pricing, parameters and code examples

`mediaexpert-pl/category` · data API · Media Expert · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/media-expert.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mediaexpert-pl%2Fcategory#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse or monitor prices across a mediaexpert.pl category (for example smartphones or TVs) page by page, then pass an item `url` to `product`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mediaexpert-pl%2Fcategory#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mediaexpert-pl%2Fcategory#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mediaexpert-pl/category", "url": "https://www.mediaexpert.pl/smartfony-i-zegarki/smartfony"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mediaexpert-pl/category', {'url': 'https://www.mediaexpert.pl/smartfony-i-zegarki/smartfony'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mediaexpert-pl/category", {
  "url": "https://www.mediaexpert.pl/smartfony-i-zegarki/smartfony"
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
	result, err := c.Run(ctx, "mediaexpert-pl/category", sandbase.Params{
		"url": "https://www.mediaexpert.pl/smartfony-i-zegarki/smartfony",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mediaexpert-pl/category` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | A mediaexpert.pl category listing URL, e.g. https://www.mediaexpert.pl/smartfony-i-zegarki/smartfony. Filters and sort orders in the query are ignored; a `page` query is used when `page` is not given.  |
| `page` | number |  | 1-based page of 30 products; pass the previous `next_page`.  |

## Details

This API retrieves a single page of 30 product listings from a specified mediaexpert.pl category URL in its default sort order. It requires a valid category listing URL and supports an optional page number for pagination. Responses provide structured product identifiers, pricing details, availability, ratings, and category breadcrumbs.

### Use cases

- Scrape product identifiers and catalog listings across entire Media Expert department categories.
- Monitor regular and promotional PLN price changes on consumer electronics over time.
- Collect product listing URLs to feed downstream item-level scraping pipelines.
- Track store availability and customer rating trends across specific brands within a category.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mediaexpert-pl/category" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"page": 1, "url": "https://www.mediaexpert.pl/smartfony-i-zegarki/smartfony"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page of 30 products; pass the previous `next_page`. |
| `url` | string | Yes | A mediaexpert.pl category listing URL, e.g. https://www.mediaexpert.pl/smartfony-i-zegarki/smartfony. Filters and sort orders in the query are ignored; a `page` query is used when `page` is not given. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category_id": 13170,
  "category_path": [
    {
      "name": "Smartfony i zegarki",
      "url": "https://www.mediaexpert.pl/smartfony-i-zegarki"
    }
  ],
  "country": "PL",
  "items": [
    {
      "availability": {
        "in_store": true,
        "label": "Dostępny od ręki",
        "status": "available"
      },
      "brand": "MOTOROLA",
      "ean": "0840493614847",
      "image": "https://www.mediaexpert.pl/media/cache/resolve/gallery/images/94/9436318/Smartfon-MOTOROLA-Moto-G87-5G-12-256GB-6-78-120Hz-Stalowy-1.jpg",
      "name": "Smartfon MOTOROLA Moto G87 5G 8/256GB 6.78\" 120Hz Stalowy",
      "offer_id": "2152691696",
      "price": {
        "currency": "PLN",
        "current": 1699.99,
        "list": null,
        "lowest_30_days": null,
        "with_code": null
      },
      "product_id": "9436320",
      "rating": {
        "average": 4.8,
        "count": 43
      },
      "seller": {
        "id": "0",
        "name": "Media Expert"
      },
      "sku": "2111799",
      "url": "https://www.mediaexpert.pl/smartfony-i-zegarki/smartfony/smartfon-motorola-moto-g87-5g-8-256gb-6-78-120hz-stalowy"
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798477321507,
  "page": 1,
  "page_size": 30,
  "pages": 77,
  "total": 2307,
  "url": "https://www.mediaexpert.pl/smartfony-i-zegarki/smartfony"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category_id` | Internal numeric identifier for the queried category. |
| `category_path[].name` | Display label for a category level within the navigation hierarchy. |
| `items[].product_id` | Unique numeric string identifier for the product. |
| `items[].sku` | Stock keeping unit identifier used by Media Expert. |
| `items[].ean` | European Article Number barcode string for the item. |
| `items[].price.current` | Current sale price for the product in Polish Zloty (PLN). |
| `items[].availability.status` | Inventory status code indicating item availability (such as 'available'). |
| `items[].rating.average` | Average customer review score for the product on a 5-point scale. |
| `next_page` | Integer index of the subsequent page, or null if the final page has been reached. |
| `total` | Total count of items available across all pages in the category. |

### Notes

- Search result URLs and custom query parameter filters or sort orders are ignored by the endpoint.
- Pagination is 1-based with 30 items per page; advance by passing the returned `next_page` value to the `page` input parameter.
- You can take the `items[].url` field from this response and pass it directly to [mediaexpert-pl/product](product.md) to extract full item specifications.
- Data comes from Media Expert and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mediaexpert-pl/category.json`](../../../catalog/models/mediaexpert-pl/category.json) · Store page: https://www.sandbase.ai/model/mediaexpert-pl/category
