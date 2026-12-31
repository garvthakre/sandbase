# Action Product Search API: pricing, parameters and code examples

`action/search` · data API · Action · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/action.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=action%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Finding Action products and prices by keyword in a given country; pass `product_id` and the same `country` to `product` for specifications and EANs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=action%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=action%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "action/search", "query": "kaars"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('action/search', {'query': 'kaars'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("action/search", {
  "query": "kaars"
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
	result, err := c.Run(ctx, "action/search", sandbase.Params{
		"query": "kaars",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/action/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; pass the previous `next_page`.  |
| `query` | string | yes | Search text in the market's language (product names, brands, product types).  |
| `country` | string |  | Action market as the storefront's locale path prefix (language-country): nl-nl, nl-be, fr-be, de-de, de-at, de-ch, fr-ch, it-ch, fr-fr, fr-lu, it-it, es-es, pt-pt, pl-pl, cs-cz, sk-sk, sl-si, hr-hr, ro-ro. Defaults to…  |

## Details

The Action Search API searches the Action catalog by keyword within a designated regional storefront. It accepts a search query, an optional locale-based country code, and a page number, returning up to 24 matching products per page along with pagination metadata. Each result includes basic product identifiers, pricing, images, ratings, promotional statuses, and store availability flags.

### Use cases

- Search for products and current shelf prices across specific Action country storefronts.
- Track promotional pricing and weekly deal flags for target search terms.
- Collect product IDs by keyword to fetch detailed specifications using the product endpoint.
- Monitor regional assortment and product availability by querying different market locales.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/action/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "kaars"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | Action market as the storefront's locale path prefix (language-country): nl-nl, nl-be, fr-be, de-de, de-at, de-ch, fr-ch, it-ch, fr-fr, fr-lu, it-it, es-es, pt-pt, pl-pl, cs-cz, sk-sk, sl-si, hr-hr, ro-ro. Defaults to nl-nl (Netherlands). |
| `page` | number | No | 1-based page; pass the previous `next_page`. |
| `query` | string | Yes | Search text in the market's language (product names, brands, product types). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 24,
  "country": "NL",
  "currency": "EUR",
  "items": [
    {
      "available_in_stores": true,
      "brand": null,
      "discount": null,
      "image": "https://asset.action.com/image/upload/3203856_8712628500603-111_01_kvwif9",
      "images": [
        "https://asset.action.com/image/upload/3203856_8712628500603-111_01_kvwif9"
      ],
      "is_deal": false,
      "is_new": false,
      "labels": [],
      "name": "Treewick geurkaars",
      "original_price": null,
      "price": 1.42,
      "product_id": "3203856",
      "promotion": null,
      "rating": {
        "average": 4.5,
        "count": 2
      },
      "stock_level": null,
      "subtitle": "8 x 6 x 6,5 cm | diverse varianten",
      "unit_price": "€ 1,42/st",
      "url": "https://www.action.com/nl-nl/p/3203856/treewick-geurkaars/"
    }
  ],
  "language": "nl",
  "market": "nl-nl",
  "next_page": 2,
  "observed_at_ms": 1798474258811,
  "page": 1,
  "page_size": 24,
  "pages": 6,
  "query": "kaars",
  "total": 142
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of products matching the search query across all pages. |
| `next_page` | The 1-based index of the subsequent results page, or null if there are no further pages. |
| `items[].product_id` | Action internal article number as a string. |
| `items[].name` | Product title as displayed in the specified market storefront. |
| `items[].price` | Current shelf price as a floating-point number in the currency specified by the root currency field. |
| `items[].original_price` | Struck-through regular price prior to discounts, or null if no discount applies. |
| `items[].unit_price` | Calculated price per base unit formatted as a localized string with currency and unit symbol. |
| `items[].available_in_stores` | Boolean indicating whether the product is carried in physical store assortments. |
| `items[].rating.average` | Average customer review score on a 5-point scale. |
| `items[].labels[].code` | Standardized category or sustainability badge identifier associated with the item. |

### Notes

- The country parameter must be a supported language-country market code (such as nl-nl, de-de, or fr-fr) and defaults to nl-nl.
- Results are paginated up to 24 items per page; pass the value of next_page to page to retrieve subsequent batches.
- Queries with no matching products return an empty items list and total set to 0.
- Pass the returned items[].product_id and country to [action/product](product.md) to fetch complete specifications, descriptions, and EANs.
- Data comes from Action and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/action/search.json`](../../../catalog/models/action/search.json) · Store page: https://www.sandbase.ai/model/action/search
