# Action Product API: pricing, parameters and code examples

`action/product` · data API · Action · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/action.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=action%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Details, specs and EANs of a known Action article, or its price in another market (the article number is shared across markets).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=action%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=action%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "action/product", "product_id": "3203856"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('action/product', {'product_id': '3203856'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("action/product", {
  "product_id": "3203856"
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
	result, err := c.Run(ctx, "action/product", sandbase.Params{
		"product_id": "3203856",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/action/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively an action.com product page URL, e.g. https://www.action.com/nl-nl/p/3201090/treewick-geurkaars/. Its locale sets the market.  |
| `country` | string |  | Action market as the storefront's locale path prefix (language-country): nl-nl, nl-be, fr-be, de-de, de-at, de-ch, fr-ch, it-ch, fr-fr, fr-lu, it-it, es-es, pt-pt, pl-pl, cs-cz, sk-sk, sl-si, hr-hr, ro-ro. Defaults to…  |
| `product_id` | string |  | Action article number, e.g. `3201090` (the number after /p/ in the product URL). Pattern: ^\s*[0-9]{1,10}\s*$.  |

## Details

The Action Product API returns detailed information for a single Action catalog item, including localized shelf prices, product specifications, EAN barcodes, images, and category hierarchy. It accepts either an Action product ID and an optional market code, or a direct Action product page URL.

### Use cases

- Look up product specifications and EAN barcodes for a known Action article number.
- Compare localized shelf pricing and promotional deals for the same item across different European markets.
- Enrich an inventory catalog with official product descriptions, dimensions, and image links.
- Verify store availability and customer review ratings for a specific article.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/action/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": "3203856"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | Action market as the storefront's locale path prefix (language-country): nl-nl, nl-be, fr-be, de-de, de-at, de-ch, fr-ch, it-ch, fr-fr, fr-lu, it-it, es-es, pt-pt, pl-pl, cs-cz, sk-sk, sl-si, hr-hr, ro-ro. Defaults to nl-nl (Netherlands). |
| `product_id` | string | No | Action article number, e.g. `3201090` (the number after /p/ in the product URL). Pattern: ^\s*[0-9]{1,10}\s*$. |
| `url` | string | No | Alternatively an action.com product page URL, e.g. https://www.action.com/nl-nl/p/3201090/treewick-geurkaars/. Its locale sets the market. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "aisle": "Kaarsen",
  "available_in_stores": true,
  "brand": null,
  "brand_type": null,
  "category": {
    "name": "Wonen",
    "url": "https://www.action.com/nl-nl/c/wonen/"
  },
  "country": "NL",
  "currency": "EUR",
  "description": "Gun jezelf een momentje van ontspanning met deze luxe Treewick geurkaars. Kies jouw favoriete geur uit alle warme geurvarianten.",
  "discount": null,
  "eans": [
    "8712628500603"
  ],
  "highlights": [
    "Met houten lont"
  ],
  "image": "https://asset.action.com/image/upload/3203856_8712628500603-111_01_kvwif9",
  "images": [
    "https://asset.action.com/image/upload/3203856_8712628500603-111_01_kvwif9"
  ],
  "is_deal": false,
  "is_new": false,
  "labels": [],
  "language": "nl",
  "market": "nl-nl",
  "name": "Treewick geurkaars",
  "observed_at_ms": 1798477318978,
  "original_price": null,
  "price": 1.42,
  "product_id": "3203856",
  "promotion": null,
  "rating": {
    "average": 4.5,
    "count": 2
  },
  "specs": [
    {
      "name": "Aantal branduren",
      "value": "15 uur"
    }
  ],
  "stock_level": null,
  "subcategory": {
    "name": "Decoratie",
    "url": "https://www.action.com/nl-nl/c/wonen/woonaccessoires/"
  },
  "subtitle": "8 x 6 x 6,5 cm | diverse varianten",
  "unit_price": "€ 1,42/st",
  "url": "https://www.action.com/nl-nl/p/3203856/treewick-geurkaars/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product_id` | The unique Action article number identifying the product across all regional stores. |
| `price` | The current shelf price of the product formatted as a number in the local market currency. |
| `currency` | The three-letter ISO currency code associated with the specified market, such as EUR. |
| `eans[]` | List of 13-digit EAN barcode strings identified for the product variants and image assets. |
| `available_in_stores` | Boolean flag indicating whether the item is part of the physical store assortment. |
| `rating.average` | The average customer review score on a 5-point scale. |
| `rating.count` | The total number of customer ratings submitted for this article. |
| `specs[].name` | The localized attribute label in the product specification table. |
| `specs[].value` | The localized attribute value for the corresponding specification entry. |
| `images[]` | List of full URLs pointing to high-resolution product images on Action's asset CDN. |

### Notes

- Provide either `product_id` (numeric string) or `url`; when using a URL, the locale path automatically defines the target market.
- The `country` parameter defaults to `nl-nl` and accepts hyphenated language-country locale codes such as `de-de`, `fr-fr`, or `pl-pl`.
- Article numbers are shared across markets, allowing direct cross-market price lookups without changing the `product_id`.
- To discover article numbers by keyword or browse discounted items, use [action/search](search.md) or [action/weekly-deals](weekly-deals.md).
- Data comes from Action and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/action/product.json`](../../../catalog/models/action/product.json) · Store page: https://www.sandbase.ai/model/action/product
