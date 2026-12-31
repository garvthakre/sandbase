# LEGO.com Catalog Search API: pricing, parameters and code examples

`lego/search` · data API · LEGO.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lego-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lego%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here when you know a keyword or set number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lego%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lego%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lego/search", "query": "millennium falcon"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lego/search', {'query': 'millennium falcon'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lego/search", {
  "query": "millennium falcon"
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
	result, err := c.Run(ctx, "lego/search", sandbase.Params{
		"query": "millennium falcon",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lego/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `sort` | string |  | Sort id as the site lists it in sort_options (KEY_DIRECTION).  |
| `query` | string | yes | Search words or a set number.  |
| `locale` | string |  | Storefront locale sent as the x-locale header (language-REGION, e.g. en-US, en-GB, de-DE, fr-CA). Selects currency, price, availability and the regional SKU. Verified live: en-US and en-GB. Pattern:…  |
| `filters` | array |  | Filters.  |
| `per_page` | number |  | Results per page; the gateway rejects more than 40.  |

## Details

Returns product search results from the LEGO.com storefront catalog for a specified keyword query or set number. Results include product details like price, piece count, availability status, facets, and sorting options. Requests require a query string and accept pagination, sorting, filtering, and regional storefront locale parameters.

### Use cases

- Search for specific LEGO sets by product name or set number.
- Display catalog product tiles with pricing, piece count, and current availability status.
- Filter search results by price ranges, categories, or play types using returned facet values.
- Show related search terms and alternative sorting options on search result pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lego/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "millennium falcon"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `filters` | array<object> | No | Filters. |
| `locale` | string | No | Storefront locale sent as the x-locale header (language-REGION, e.g. en-US, en-GB, de-DE, fr-CA). Selects currency, price, availability and the regional SKU. Verified live: en-US and en-GB. Pattern: ^[a-zA-Z]{2}-[a-zA-Z]{2}$. |
| `page` | number | No | Page. |
| `per_page` | number | No | Results per page; the gateway rejects more than 40. |
| `query` | string | Yes | Search words or a set number. |
| `sort` | string | No | Sort id as the site lists it in sort_options (KEY_DIRECTION). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 24,
  "facets": [
    {
      "id": "product.facet.playType",
      "key": "categories.id",
      "name": "Play type",
      "values": [
        {
          "count": 47,
          "from": null,
          "label_key": "lbt",
          "name": "Build Together",
          "to": null,
          "value": "5ac5e813-755c-45e5-a6d0-294beb24c6dc"
        }
      ]
    }
  ],
  "locale": "en-US",
  "next_page": 2,
  "observed_at_ms": 1798474344343,
  "page": 1,
  "per_page": 24,
  "products": [
    {
      "id": "75375",
      "image": "https://www.lego.com/cdn/cs/set/assets/bltea91c53f2609bfa5/75375.png",
      "kind": "SingleVariantProduct",
      "name": "Millennium Falcon™",
      "product_code": "75375",
      "slug": "millennium-falcon-75375",
      "theme": "Star Wars™",
      "url": "https://www.lego.com/en-us/product/millennium-falcon-75375",
      "variants": [
        {
          "age_range": "18+",
          "availability_status": "E_AVAILABLE",
          "availability_text": "Available now",
          "can_add_to_bag": true,
          "flags": [],
          "id": "6470424",
          "is_new": false,
          "list_price": {
            "cents": 8499,
            "currency": null,
            "formatted": "$84.99"
          },
          "on_sale": false,
          "piece_count": 921,
          "price": {
            "cents": 8499,
            "currency": "USD",
            "formatted": "$84.99"
          },
          "rating": 4.6059,
          "sale_percentage": 0,
          "sku": "6470424"
        }
      ]
    }
  ],
  "query": "millennium falcon",
  "redirect_url": null,
  "related_searches": [
    "75375 millennium falcon"
  ],
  "result_for": "millennium falcon",
  "result_id": "fc70c8a3-55c2-478a-b5b5-2db202546c26",
  "sort_options": [
    {
      "direction": "DESC",
      "key": "RELEVANCE",
      "label": "Relevance"
    }
  ],
  "total": 100,
  "total_pages": 5
}
```

### Response fields

| Field | Meaning |
|---|---|
| `products[].id` | The unique product identifier, commonly matching the LEGO set number. |
| `products[].slug` | The URL-friendly product identifier that can be passed to the product endpoint. |
| `products[].product_code` | The catalog set code used to retrieve product reviews. |
| `products[].variants[].sku` | The regional stock keeping unit (SKU) identifier used to check store inventory. |
| `products[].variants[].price.cents` | The current selling price in integer cents. |
| `products[].variants[].availability_status` | The stock availability code, such as E_AVAILABLE or R_RETIRED. |
| `products[].variants[].piece_count` | The total number of LEGO pieces included in the set. |
| `facets[].values[].value` | The category or attribute identifier that can be used inside the filters request array. |
| `sort_options[].key` | The sort attribute name used when constructing the sort parameter. |
| `next_page` | The page number for the next batch of paginated results, or null when on the final page. |

### Notes

- The maximum allowed per_page value is 40; higher values are rejected by the gateway.
- The locale parameter must follow the language-REGION pattern (such as en-US or en-GB) and controls regional SKU, currency, and availability.
- To retrieve comprehensive product specifications, pass products[].slug to [lego/product](product.md).
- To check in-store stock availability, pass products[].variants[].sku to [lego/find-stores](find-stores.md).
- Data comes from LEGO.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lego/search.json`](../../../catalog/models/lego/search.json) · Store page: https://www.sandbase.ai/model/lego/search
