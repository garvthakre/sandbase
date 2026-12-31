# Amazon Germany Keyword Search API: pricing, parameters and code examples

`amazon-de/search` · data API · Amazon Germany · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-germany.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-de%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need ASINs for a keyword; then call product or offers on a result.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-de%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-de%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-de/search", "query": "bosch akkuschrauber"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-de/search', {'query': 'bosch akkuschrauber'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-de/search", {
  "query": "bosch akkuschrauber"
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
	result, err := c.Run(ctx, "amazon-de/search", sandbase.Params{
		"query": "bosch akkuschrauber",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-de/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `query` | string | yes | Query.  |
| `language` | string |  | Storefront copy language (amazon.de `language` parameter). Default German.  |

## Details

This API executes keyword searches on amazon.de and returns a paginated list of product search cards. Each result includes the product's ASIN, title, pricing, ratings, primary image, product URL, and advertising status based on delivery to postal code 10115 (Berlin). The only required input is the search query string, with optional parameters for pagination and storefront display language.

### Use cases

- Find ASINs associated with specific brand or product search queries to query detailed product data.
- Track search ranking positions and organic versus sponsored visibility for target keywords on amazon.de.
- Monitor displayed retail prices and rating counts across competing products in the German marketplace.
- Audit search result coverage and storefront copy changes under different localization settings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-de/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "bosch akkuschrauber"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Storefront copy language (amazon.de `language` parameter). Default German. |
| `page` | number | No | Page. |
| `query` | string | Yes | Query. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 16,
  "delivery_location": {
    "city": "Berlin",
    "country": "DE",
    "postcode": "10115"
  },
  "has_more": true,
  "marketplace": "amazon.de",
  "next_page": 2,
  "observed_at_ms": 1798333102707,
  "page": 1,
  "query": "bosch akkuschrauber",
  "results": [
    {
      "asin": "B015WGDX6E",
      "image_url": "https://m.media-amazon.com/images/I/71BZCpITTYL._AC_UY218_.jpg",
      "price": {
        "amount": 132.82,
        "currency": "EUR",
        "display": "132,82 €"
      },
      "rating": 4.8,
      "rating_count": 19128,
      "sponsored": false,
      "title": "Bosch PRO 12V System Akku Bohrschrauber GSR 12V-15 (inkl. 2x2.0 Akku, Ladegerät, 39tlg.-Zubehör-Set, Werkzeugtasche) - Amazon Exclusive",
      "url": "https://www.amazon.de/dp/B015WGDX6E"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of product results returned in the current response page. |
| `delivery_location.postcode` | The German postal code used to determine localized product availability and pricing. |
| `has_more` | Boolean flag indicating whether further pages of search results are available. |
| `next_page` | The page index to supply in subsequent requests to retrieve the next set of results. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the search results were collected. |
| `results[].asin` | The standard 10-character Amazon Standard Identification Number for the item. |
| `results[].price.amount` | The numerical price of the item formatted as a floating-point value. |
| `results[].price.currency` | The ISO 4217 currency code for the price, such as EUR. |
| `results[].rating` | The average customer review score on a 5-point scale. |
| `results[].sponsored` | Boolean indicator showing if the result is an ad or sponsored placement. |

### Notes

- Delivery estimates and displayed prices are fixed to postal code 10115 (Berlin, DE).
- Pagination is controlled using the 1-based `page` integer parameter alongside the `next_page` and `has_more` response fields.
- Storefront copy defaults to German (`de_DE`), but alternative language codes can be passed via the `language` parameter.
- Use the extracted ASINs with [amazon-de/product](product.md) or [amazon-de/offers](offers.md) to fetch complete item specifications and seller listings.
- Data comes from Amazon Germany and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-de/search.json`](../../../catalog/models/amazon-de/search.json) · Store page: https://www.sandbase.ai/model/amazon-de/search
