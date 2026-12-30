# Pichau Category API: pricing, parameters and code examples

`pichau-com-br/category` · data API · Pichau · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pichau.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pichau-com-br%2Fcategory#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get product cards, stock status, promotions, and filter facets for a Pichau department by providing a category path or URL with pagination options.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pichau-com-br%2Fcategory#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pichau-com-br%2Fcategory#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pichau-com-br/category", "path": "hardware/placa-de-video"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pichau-com-br/category', {'path': 'hardware/placa-de-video'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pichau-com-br/category", {
  "path": "hardware/placa-de-video"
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
	result, err := c.Run(ctx, "pichau-com-br/category", sandbase.Params{
		"path": "hardware/placa-de-video",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pichau-com-br/category` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted pichau.com.br category URL, e.g. https://www.pichau.com.br/hardware/placa-de-video. Give either path or url.  |
| `page` | number |  | 1-based page number; 36 products per page.  |
| `path` | string |  | Category path without leading slash, 1-4 slug segments, e.g. hardware/placa-de-video. Give either path or url.  |
| `sort` | string |  | Sort order: price-asc, price-desc, name-asc or name-desc; omitted = the site's default order.  |
| `limit` | number |  | Return at most this many of the page's 36 cards (the page is fetched whole; items_on_page reports its size). Default 36.  |
| `filters` | object |  | Aggregation filters as `<attribute_code>: <option value>` pairs taken from a previous result's facets, e.g. {"marcas": "275"} (brand Galax) or {"category_uid": "MTk="}. Keys are lowercase attribute codes; values are…  |
| `include_facets` | boolean |  | Include the facets (aggregations) block; false to keep the answer small.  |

## Details

The Pichau Category API returns paginated category metadata, product cards, and filter facets for a specified department on Pichau. It requires either a category relative path (such as 'hardware/placa-de-video') or a full category URL. The response includes up to 36 product listings per page along with pricing, stock status, promotions, and aggregation filters.

### Use cases

- Retrieve product listings and prices under specific hardware categories like graphics cards or processors.
- Extract available category facets and attributes to power secondary filtering interfaces.
- Collect category metadata including navigation breadcrumbs, category IDs, and total product counts.
- Monitor stock status and promotional discounts across entire catalog departments.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pichau-com-br/category" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "hardware/placa-de-video"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `filters` | object | No | Aggregation filters as `<attribute_code>: <option value>` pairs taken from a previous result's facets, e.g. {"marcas": "275"} (brand Galax) or {"category_uid": "MTk="}. Keys are lowercase attribute codes; values are option values. Passed through to the listing URL as query parameters. |
| `include_facets` | boolean | No | Include the facets (aggregations) block; false to keep the answer small. |
| `limit` | number | No | Return at most this many of the page's 36 cards (the page is fetched whole; items_on_page reports its size). Default 36. |
| `page` | number | No | 1-based page number; 36 products per page. |
| `path` | string | No | Category path without leading slash, 1-4 slug segments, e.g. hardware/placa-de-video. Give either path or url. |
| `sort` | string | No | Sort order: price-asc, price-desc, name-asc or name-desc; omitted = the site's default order. |
| `url` | string | No | A pasted pichau.com.br category URL, e.g. https://www.pichau.com.br/hardware/placa-de-video. Give either path or url. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": {
    "breadcrumbs": [
      {
        "id": 4,
        "name": "Hardware",
        "url": "https://www.pichau.com.br/hardware",
        "url_path": "hardware"
      }
    ],
    "id": 19,
    "meta_description": "Confira as melhores opções de placa de vídeo (VGA) para notebook ou PC aqui na Pichau. NVidia, AMD, Intel Arc, Melhores marcas!",
    "meta_title": "Placas de Vídeo: Confira as Melhores Opções do Mercado | Pichau",
    "name": "Placa de Vídeo",
    "product_count": 960,
    "url": "https://www.pichau.com.br/hardware/placa-de-video",
    "url_key": "placa-de-video",
    "url_path": "hardware/placa-de-video"
  },
  "current_page": 1,
  "facets": [
    {
      "code": "price",
      "label": "Price",
      "options": [
        {
          "count": 882,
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
        "id": 213,
        "name": "Vinik ",
        "url_key": "vinik"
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
      "gtin": "7908445451704",
      "id": 69374,
      "image_url": "https://media.pichau.com.br/media/catalog/product/cache/74c1057f7991b4edb2bc7bdaa94de933/g/p/gpuvkr52302gbbh34.jpg",
      "in_stock": true,
      "is_openbox": false,
      "is_presale": false,
      "labels": [
        "Frete Grátis: Sul e Sudeste"
      ],
      "name": "Placa de Video Vinik Radeon R5 230, 2GB, GDDR3, Low Profile, 64-bit, GPUVKR52302GBH3",
      "only_x_left_in_stock": null,
      "price": {
        "base": 423.52,
        "cash": 279.99,
        "cash_discount_percent": 15,
        "cash_method": "PIX",
        "currency": "BRL",
        "final": 329.4,
        "max_installments": 12,
        "min_installment": 27.45
      },
      "product_type": "SimpleProduct",
      "promotion": null,
      "rating": {
        "count": null,
        "percent": null
      },
      "sku": "GPUVKR52302GBH3",
      "stock_status": "IN_STOCK",
      "url": "https://www.pichau.com.br/placa-de-video-vinik-radeon-r5-230-2gb-gddr3-low-profile-64-bit-gpuvkr52302gbh3",
      "url_key": "placa-de-video-vinik-radeon-r5-230-2gb-gddr3-low-profile-64-bit-gpuvkr52302gbh3",
      "warranty": "12 Meses"
    }
  ],
  "items_on_page": 36,
  "next_page": 2,
  "observed_at_ms": 1798477348344,
  "page": 1,
  "page_size": 36,
  "path": "hardware/placa-de-video",
  "sort": null,
  "total_count": 885,
  "total_pages": 25,
  "url": "https://www.pichau.com.br/hardware/placa-de-video"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category.breadcrumbs[].name` | Display name of a parent category in the navigational hierarchy. |
| `category.product_count` | Total number of products assigned to this category. |
| `facets[].code` | Attribute identifier key used to apply facet filtering on subsequent requests. |
| `facets[].options[].value` | Value identifier to pass under the filters parameter for this facet option. |
| `items[].sku` | Stock keeping unit identifier for the product item. |
| `items[].price.cash` | Discounted purchase price in Brazilian Real (BRL) when paying via instant cash methods like PIX. |
| `items[].price.final` | Standard full purchase price in Brazilian Real (BRL). |
| `items[].stock_status` | Current product availability state, such as 'IN_STOCK'. |
| `items[].promotion.discount_percent` | Active promotional discount rate expressed as a percentage. |
| `total_pages` | Total number of available pages based on the 36-item default page size. |

### Notes

- You must supply either `path` (without a leading slash) or `url`; both accept nested categories up to 4 slug levels deep.
- Pagination is 1-based with a default of 36 items per page; use the `limit` parameter to restrict the count of returned cards.
- Set `include_facets` to false to reduce payload size when filter options are not required.
- To retrieve detailed specs, warranties, or media for a single item found in the listing, pass its URL to [pichau-com-br/product](product.md).
- Data comes from Pichau and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pichau-com-br/category.json`](../../../catalog/models/pichau-com-br/category.json) · Store page: https://www.sandbase.ai/model/pichau-com-br/category
