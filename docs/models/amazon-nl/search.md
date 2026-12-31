# Amazon Netherlands Product Search API: pricing, parameters and code examples

`amazon-nl/search` · data API · Amazon Netherlands · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-netherlands.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-nl%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Amazon.nl by keyword and return one result page: ASIN, title, EUR price and list price, rating and rating count, Prime badge, sponsored flag and product URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-nl%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-nl%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-nl/search", "query": "echo dot"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-nl/search', {'query': 'echo dot'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-nl/search", {
  "query": "echo dot"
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
	result, err := c.Run(ctx, "amazon-nl/search", sandbase.Params{
		"query": "echo dot",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-nl/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `query` | string | yes | Search keywords, as typed in the Amazon.nl search box.  |

## Details

The Amazon Netherlands Search API searches Amazon.nl by keyword and returns structured data for a single page of search results. It accepts a search query and an optional page number, returning matches with pricing in EUR, customer ratings, badges, and product URLs.

### Use cases

- Track product search rankings and keyword positioning on Amazon.nl.
- Monitor competitor pricing, list prices, and badges across product categories.
- Identify sponsored search placements versus organic search listings.
- Discover ASINs matching specific search terms for downstream catalog enrichment.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-nl/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "echo dot"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page. |
| `query` | string | Yes | Search keywords, as typed in the Amazon.nl search box. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 48,
  "country": "NL",
  "has_more": true,
  "next_page": 2,
  "observed_at_ms": 1798474013644,
  "page": 1,
  "query": "echo dot",
  "results": [
    {
      "asin": "B09B8X9RGM",
      "badge": "Amazon's Keuze",
      "delivery_text": "GRATIS bezorging za, 2 jan",
      "image_url": "https://m.media-amazon.com/images/I/71j4Y+WCdGL._AC_UL320_.jpg",
      "list_price": {
        "amount": null,
        "currency": null,
        "display": null
      },
      "price": {
        "amount": 89.99,
        "currency": "EUR",
        "display": "€ 89,99"
      },
      "prime": false,
      "rating": 4.5,
      "rating_count": 198441,
      "sponsored": false,
      "title": "Amazon Echo Dot (model 2022) – Imposant geluid – Smartspeaker met wifi, bluetooth en Alexa – spreekt Nederlands – Antraciet, met Alexa+ Early Access",
      "url": "https://www.amazon.nl/dp/B09B8X9RGM"
    }
  ],
  "url": "https://www.amazon.nl/s?k=echo+dot&page=1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of product results returned on the current response page. |
| `has_more` | Boolean indicator that is true if subsequent search result pages are available. |
| `next_page` | The page number for the next set of search results, or null if no further pages exist. |
| `results[].asin` | The 10-character Amazon Standard Identification Number identifying the product. |
| `results[].badge` | The promotional badge text displayed on the listing, such as 'Amazon's Keuze' or 'Bestseller', or null if absent. |
| `results[].price.amount` | The numeric selling price of the item in the specified currency. |
| `results[].price.currency` | The three-letter ISO currency code for the price, such as EUR. |
| `results[].rating` | The average customer review score out of 5 stars. |
| `results[].rating_count` | The total count of customer ratings submitted for the product. |
| `results[].sponsored` | Boolean indicating whether the result is a paid advertisement or an organic result. |

### Notes

- Pagination supports values from page 1 up to page 20 using the `page` request parameter.
- Requesting a blocked or unavailable page returns an error response.
- To retrieve detailed specifications or seller offers for an ASIN found in search results, use [amazon-nl/product](product.md) or [amazon-nl/offer](offer.md).
- Data comes from Amazon Netherlands and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-nl/search.json`](../../../catalog/models/amazon-nl/search.json) · Store page: https://www.sandbase.ai/model/amazon-nl/search
