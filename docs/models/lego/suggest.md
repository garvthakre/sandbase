# LEGO.com Suggest API: pricing, parameters and code examples

`lego/suggest` · data API · LEGO.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lego-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lego%2Fsuggest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a vague or partial name into search terms or a product slug before calling search or product.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lego%2Fsuggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lego%2Fsuggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lego/suggest", "query": "millennium falcon"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lego/suggest', {'query': 'millennium falcon'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lego/suggest", {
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
	result, err := c.Run(ctx, "lego/suggest", sandbase.Params{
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

Same call via the path form: `POST /v1/api/lego/suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum text suggestions and maximum product suggestions, each.  |
| `query` | string | yes | Query.  |
| `locale` | string |  | Storefront locale sent as the x-locale header (language-REGION, e.g. en-US, en-GB, de-DE, fr-CA). Selects currency, price, availability and the regional SKU. Verified live: en-US and en-GB. Pattern:…  |

## Details

This API provides typeahead auto-complete suggestions and matching product preview tiles for partial or complete search queries. It accepts a search query along with an optional storefront locale and result limit. The response includes recommended query strings and matching product details such as prices, piece counts, and availability.

### Use cases

- Power a real-time typeahead search dropdown in an e-commerce storefront or catalog app.
- Resolve partial LEGO set names or model numbers into canonical product slugs before querying detailed product records.
- Display instant product preview tiles with pricing and stock availability as users type.
- Suggest refined search terms to help users discover specific set variants and themes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lego/suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "millennium falcon"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum text suggestions and maximum product suggestions, each. |
| `locale` | string | No | Storefront locale sent as the x-locale header (language-REGION, e.g. en-US, en-GB, de-DE, fr-CA). Selects currency, price, availability and the regional SKU. Verified live: en-US and en-GB. Pattern: ^[a-zA-Z]{2}-[a-zA-Z]{2}$. |
| `query` | string | Yes | Query. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "locale": "en-US",
  "observed_at_ms": 1798474350284,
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
          "rating": 4.6,
          "sale_percentage": 0,
          "sku": "6470424"
        }
      ]
    }
  ],
  "query": "millennium falcon",
  "suggestions": [
    "millennium falcon"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `query` | The search term submitted in the request. |
| `locale` | The storefront locale applied to the response, matching a language-REGION format such as en-US. |
| `suggestions[]` | Recommended text query completions matching the input string. |
| `products[].id` | The primary LEGO set or product identifier. |
| `products[].slug` | The URL-friendly product slug used to retrieve full product details. |
| `products[].variants[].sku` | The unique regional inventory stock keeping unit identifier. |
| `products[].variants[].availability_status` | Current stock status code for the variant, such as E_AVAILABLE or R_RETIRED. |
| `products[].variants[].price.cents` | Current selling price represented as an integer in cents. |
| `products[].variants[].piece_count` | Total number of LEGO pieces included in the set. |
| `products[].variants[].rating` | Average user review score on a 5-point scale. |

### Notes

- The `locale` parameter must match the `^[a-zA-Z]{2}-[a-zA-Z]{2}$` pattern and determines the currency, localized pricing, and regional SKU availability.
- The `limit` parameter caps both the text suggestions and the product matches independently up to the specified number.
- Use the returned `products[].slug` to fetch comprehensive set data from [lego/product](product.md) or submit a refined query to [lego/search](search.md).
- Data comes from LEGO.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lego/suggest.json`](../../../catalog/models/lego/suggest.json) · Store page: https://www.sandbase.ai/model/lego/suggest
