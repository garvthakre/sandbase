# Amazon France Product Search API: pricing, parameters and code examples

`amazon-fr/search` · data API · Amazon France · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-france.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-fr%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find amazon.fr products by keyword before reading one with `product`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-fr%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-fr%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-fr/search", "query": "trust ody ii clavier sans fil"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-fr/search', {'query': 'trust ody ii clavier sans fil'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-fr/search", {
  "query": "trust ody ii clavier sans fil"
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
	result, err := c.Run(ctx, "amazon-fr/search", sandbase.Params{
		"query": "trust ody ii clavier sans fil",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-fr/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Results page, 1 to 20 (Amazon's limit). Default 1.  |
| `query` | string | yes | Search keywords.  |
| `country` | string |  | ISO 3166-1 alpha-2 delivery country outside France. Mutually exclusive with `postcode`. Pattern: ^[A-Za-z]{2}$.  |
| `postcode` | string |  | French postcode to deliver to. Mutually exclusive with `country`. Pattern: ^[0-9]{5}$.  |

## Details

This API searches Amazon.fr by keyword and returns up to 20 product cards per page with pricing, ratings, ASINs, and delivery snippets. It requires a search query and optionally accepts pagination parameters alongside a French postcode or international country code to localize delivery details. Use this endpoint to locate products on Amazon France before fetching full item details.

### Use cases

- Look up ASINs by keyword to pass into the product details endpoint.
- Track search visibility and sponsored ad placements for specific brand keywords on Amazon.fr.
- Compare product prices and ratings across top search results for French marketplace listings.
- Check localized delivery estimates and shipping costs for specific French postcodes or delivery countries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-fr/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "trust ody ii clavier sans fil"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | ISO 3166-1 alpha-2 delivery country outside France. Mutually exclusive with `postcode`. Pattern: ^[A-Za-z]{2}$. |
| `page` | number | No | Results page, 1 to 20 (Amazon's limit). Default 1. |
| `postcode` | string | No | French postcode to deliver to. Mutually exclusive with `country`. Pattern: ^[0-9]{5}$. |
| `query` | string | Yes | Search keywords. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 54,
  "country": "FR",
  "destination": {
    "city": null,
    "country_code": null,
    "label": "Royaume-Uni",
    "location_type": null,
    "postcode": null,
    "state": null
  },
  "destination_verified": false,
  "has_more": true,
  "next_page": 2,
  "observed_at_ms": 1798333116813,
  "page": 1,
  "query": "trust ody ii clavier sans fil",
  "results": [
    {
      "asin": "B0GFBS22KN",
      "delivery_text": "Livraison à 4,35 € jeu. 7 janv.",
      "image_url": "https://m.media-amazon.com/images/I/71VY7aEFpOL._AC_UL320_.jpg",
      "price": {
        "amount": 19.99,
        "currency": "EUR",
        "display": "19,99 €"
      },
      "rating": 4.3,
      "review_count": 846,
      "sponsored": true,
      "title": "Trust Vira Clavier sans Fil Bluetooth AZERTY Français, Rechargeable, Noir",
      "url": "https://www.amazon.fr/dp/B0GFBS22KN"
    }
  ],
  "url": "https://www.amazon.fr/s?k=trust+ody+ii+clavier+sans+fil"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of search result items found for the query. |
| `next_page` | The subsequent page number to query, or null if there are no more pages. |
| `destination_verified` | Boolean indicating whether the delivery location was successfully bound to the session. |
| `results[].asin` | The 10-character Amazon Standard Identification Number for the product. |
| `results[].title` | The product title displayed on the search result card. |
| `results[].price.amount` | Numeric product price in EUR. |
| `results[].rating` | Average customer review score on a 5-star scale. |
| `results[].sponsored` | Boolean indicating whether the listing is a paid advertisement. |
| `results[].delivery_text` | Shipping fee and estimated delivery date string localized to the destination. |

### Notes

- The `postcode` (5-digit French postal code) and `country` (ISO 3166-1 alpha-2 code) parameters are mutually exclusive.
- Pagination is controlled via `page`, accepting integers from 1 to 20.
- Retrieve complete product listings and specifications by passing the extracted `asin` to [amazon-fr/product](product.md).
- Data comes from Amazon France and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-fr/search.json`](../../../catalog/models/amazon-fr/search.json) · Store page: https://www.sandbase.ai/model/amazon-fr/search
