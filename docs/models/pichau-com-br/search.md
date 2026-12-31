# Pichau Product Search API: pricing, parameters and code examples

`pichau-com-br/search` · data API · Pichau · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pichau.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pichau-com-br%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search the Pichau catalog using keywords and filters. Retrieve paginated product listings with stock status, pricing, ratings, promotions, and facets.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pichau-com-br%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pichau-com-br%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pichau-com-br/search", "query": "rtx 5070"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pichau-com-br/search', {'query': 'rtx 5070'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pichau-com-br/search", {
  "query": "rtx 5070"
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
	result, err := c.Run(ctx, "pichau-com-br/search", sandbase.Params{
		"query": "rtx 5070",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pichau-com-br/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number; 36 products per page.  |
| `sort` | string |  | Sort order: price-asc, price-desc, name-asc or name-desc; omitted = the site's default order.  |
| `limit` | number |  | Return at most this many of the page's 36 cards (the page is fetched whole; items_on_page reports its size). Default 36.  |
| `query` | string | yes | Free-text query, e.g. rtx 5070.  |
| `filters` | object |  | Aggregation filters as `<attribute_code>: <option value>` pairs taken from a previous result's facets, e.g. {"marcas": "275"} (brand Galax) or {"category_uid": "MTk="}. Keys are lowercase attribute codes; values are…  |
| `include_facets` | boolean |  | Include the facets (aggregations) block; false to keep the answer small.  |

## Details

Pichau Search queries Pichau's product catalog using free-text keywords and optional aggregation filters. It returns paginated product listings containing pricing, stock status, promotions, ratings, and filterable facets. Each request takes a search term along with optional pagination, sorting, and facet controls.

### Use cases

- Search for specific hardware components and computer peripherals by keyword.
- Compare PIX cash discounts and installment options across matching search results.
- Monitor real-time stock levels and ongoing promotional pricing on target catalog items.
- Extract category and brand facet IDs to drill down into structured catalog filters.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pichau-com-br/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "rtx 5070"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `filters` | object | No | Aggregation filters as `<attribute_code>: <option value>` pairs taken from a previous result's facets, e.g. {"marcas": "275"} (brand Galax) or {"category_uid": "MTk="}. Keys are lowercase attribute codes; values are option values. Passed through to the listing URL as query parameters. |
| `include_facets` | boolean | No | Include the facets (aggregations) block; false to keep the answer small. |
| `limit` | number | No | Return at most this many of the page's 36 cards (the page is fetched whole; items_on_page reports its size). Default 36. |
| `page` | number | No | 1-based page number; 36 products per page. |
| `query` | string | Yes | Free-text query, e.g. rtx 5070. |
| `sort` | string | No | Sort order: price-asc, price-desc, name-asc or name-desc; omitted = the site's default order. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "current_page": 1,
  "facets": [
    {
      "code": "price",
      "label": "Price",
      "options": [
        {
          "count": 1392,
          "label": "0-100000",
          "value": "0_100000"
        }
      ]
    }
  ],
  "filters": [],
  "items": [
    {
      "brand": {
        "id": 7368,
        "name": "INNO3D",
        "url_key": "inno3d"
      },
      "categories": [
        {
          "name": "Hardware",
          "url": "https://www.pichau.com.br/hardware",
          "url_path": "hardware"
        }
      ],
      "club_exclusive": false,
      "distribution_center": "santa-catarina",
      "gtin": "8886307700315",
      "id": 53942,
      "image_url": "https://media.pichau.com.br/media/catalog/product/cache/74c1057f7991b4edb2bc7bdaa94de933/n/5/n50703-12d7x-195064l4552.jpg",
      "in_stock": true,
      "is_openbox": false,
      "is_presale": false,
      "labels": [
        "Frete Grátis: Sul e Sudeste"
      ],
      "name": "Placa de Video INNO3D GeForce RTX 5070 X3 OC, 12GB, GDDR7, 192-bit, N50703-12D7X-195064L",
      "only_x_left_in_stock": null,
      "price": {
        "base": 10588.22,
        "cash": 6699.99,
        "cash_discount_percent": 15,
        "cash_method": "PIX",
        "currency": "BRL",
        "final": 7882.34,
        "max_installments": 12,
        "min_installment": 656.86
      },
      "product_type": "SimpleProduct",
      "promotion": null,
      "rating": {
        "count": null,
        "percent": null
      },
      "sku": "N50703-12D7X-195064L",
      "stock_status": "IN_STOCK",
      "url": "https://www.pichau.com.br/placa-de-video-inno3d-geforce-rtx-5070-x3-oc-12gb-gddr7-192-bit-n50703-12d7x-195064l",
      "url_key": "placa-de-video-inno3d-geforce-rtx-5070-x3-oc-12gb-gddr7-192-bit-n50703-12d7x-195064l",
      "warranty": "12 Meses"
    }
  ],
  "items_on_page": 36,
  "next_page": 2,
  "observed_at_ms": 1798474264179,
  "page": 1,
  "page_size": 36,
  "query": "rtx 5070",
  "query_as_searched": "rtx 5070",
  "sort": null,
  "total_count": 1421,
  "total_pages": 40,
  "url": "https://www.pichau.com.br/search?q=rtx+5070"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].id` | Unique numeric identifier for the product. |
| `items[].sku` | Manufacturer or internal stock keeping unit code. |
| `items[].url_key` | Slug string identifying the product path, suitable for querying the product details endpoint. |
| `items[].stock_status` | Current inventory availability state, such as "IN_STOCK". |
| `items[].only_x_left_in_stock` | Number of units remaining when inventory is low, or null if stock is plentiful. |
| `items[].price.cash` | Discounted purchase price in Brazilian Real (BRL) when paying via instant cash methods such as PIX. |
| `items[].price.final` | Standard card payment price in BRL before any cash payment discounts. |
| `items[].promotion.expires_at` | Timestamp indicating when the active promotional pricing ends, formatted as YYYY-MM-DD HH:MM:SS. |
| `facets[].code` | Attribute key identifier used to build filter criteria in subsequent search queries. |
| `total_count` | Total number of products matching the search query across all pages. |

### Notes

- Results return up to 36 products per page; use the 1-based `page` parameter to retrieve subsequent items.
- Queries with no matching results return an empty `items` array and a `total_count` of 0.
- The `filters` object accepts key-value pairs matching `facets[].code` and `facets[].options[].value` extracted from previous query results.
- Use the returned `items[].url_key` with [pichau-com-br/product](product.md) to fetch complete specifications, or `items[].id` with [pichau-com-br/installments](installments.md) for full payment breakdowns.
- Data comes from Pichau and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pichau-com-br/search.json`](../../../catalog/models/pichau-com-br/search.json) · Store page: https://www.sandbase.ai/model/pichau-com-br/search
