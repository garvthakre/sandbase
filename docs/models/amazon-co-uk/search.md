# Amazon UK Product Search API: pricing, parameters and code examples

`amazon-co-uk/search` · data API · Amazon UK · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-co-uk%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Amazon.co.uk by keyword and return one result page: ASIN, title, GBP price and list price, rating and rating count, Prime badge, sponsored flag and product URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-co-uk%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-co-uk%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-co-uk/search", "query": "echo dot"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-co-uk/search', {'query': 'echo dot'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-co-uk/search", {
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
	result, err := c.Run(ctx, "amazon-co-uk/search", sandbase.Params{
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

Same call via the path form: `POST /v1/api/amazon-co-uk/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `query` | string | yes | Search keywords, as typed in the Amazon.co.uk search box.  |

## Details

The Amazon UK Search API retrieves product search listings from Amazon.co.uk for a given keyword query. It returns product records containing ASINs, titles, GBP prices, ratings, Prime status, badges, and product URLs. Requests require a search query string and accept an optional page number.

### Use cases

- Tracking search rank positions for specific brand or competitor keywords on Amazon.co.uk.
- Collecting product ASINs for a search term to feed into downstream product detail lookups.
- Auditing current product prices, list prices, and promotional discounts across search result pages.
- Monitoring sponsored product placements and badges like Best Seller or Amazon's Choice for target search terms.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-co-uk/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "echo dot"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page. |
| `query` | string | Yes | Search keywords, as typed in the Amazon.co.uk search box. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 19,
  "country": "GB",
  "has_more": true,
  "next_page": 2,
  "observed_at_ms": 1798473946400,
  "page": 1,
  "query": "echo dot",
  "results": [
    {
      "asin": "B09B96TG33",
      "badge": "Amazon's Choice",
      "delivery_text": "FREE delivery Fri 8 Jan on your first eligible order to UK or Ireland",
      "image_url": "https://m.media-amazon.com/images/I/71j4Y+WCdGL._AC_UY218_.jpg",
      "list_price": {
        "amount": 79.99,
        "currency": "GBP",
        "display": "£79.99"
      },
      "price": {
        "amount": 29.99,
        "currency": "GBP",
        "display": "£29.99"
      },
      "prime": false,
      "rating": 4.7,
      "rating_count": 56115,
      "sponsored": false,
      "title": "Echo Dot (5th Gen), Charcoal | Bluetooth smart speaker, Big vibrant sound, Wi-Fi, With Alexa+ Early Access",
      "url": "https://www.amazon.co.uk/dp/B09B96TG33"
    }
  ],
  "url": "https://www.amazon.co.uk/s?k=echo+dot&ref=nb_sb_noss"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].asin` | Amazon Standard Identification Number uniquely identifying the product. |
| `results[].title` | Full display title of the product listing. |
| `results[].price.amount` | Current purchase price in GBP as a decimal number. |
| `results[].list_price.amount` | Original list price before discounts in GBP as a decimal number. |
| `results[].rating` | Average customer review score on a 5-star scale. |
| `results[].rating_count` | Total count of customer ratings submitted for the product. |
| `results[].sponsored` | Boolean flag indicating whether the listing is an ad or paid placement. |
| `results[].badge` | Amazon label assigned to the listing, such as 'Best Seller' or 'Amazon's Choice'. |
| `has_more` | Boolean indicating whether further pages of results are available. |

### Notes

- Pagination is controlled using the `page` parameter and supports values from 1 to 20.
- Prices are returned in GBP, with amount, currency code, and formatted display strings provided in `price` and `list_price`.
- You can use the retrieved `asin` values with [amazon-co-uk/product](product.md) to fetch complete listing specifications.
- For keyword autocomplete lookups prior to searching, use [amazon-co-uk/suggestions](suggestions.md).
- Data comes from Amazon UK and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-co-uk/search.json`](../../../catalog/models/amazon-co-uk/search.json) · Store page: https://www.sandbase.ai/model/amazon-co-uk/search
