# Amazon Italy Product Search API: pricing, parameters and code examples

`amazon-it/search` · data API · Amazon Italy · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-italy.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-it%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Amazon.it by keyword and return one result page: ASIN, title, EUR price and struck list price, rating and rating count, Prime badge, status badge, delivery text, sponsored flag and product URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-it%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-it%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-it/search", "query": "cavo camera raspberry pi 4 15 pin"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-it/search', {'query': 'cavo camera raspberry pi 4 15 pin'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-it/search", {
  "query": "cavo camera raspberry pi 4 15 pin"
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
	result, err := c.Run(ctx, "amazon-it/search", sandbase.Params{
		"query": "cavo camera raspberry pi 4 15 pin",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-it/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `query` | string | yes | Search keywords, as typed in the Amazon.it search box.  |
| `deliver_to_italy` | boolean |  | Move the guest session's delivery location to Italy before reading the page (one extra request pair), so Italian offers, prices, delivery promises and Prime eligibility are shown. False keeps Amazon's default location…  |

## Details

This API queries Amazon Italy (Amazon.it) by keyword and retrieves a single page of product search results. It returns core item details including ASINs, titles, EUR prices, list prices, review ratings, Prime eligibility, and delivery estimates. Requests accept a search query string, an optional page number, and a flag to set an Italian delivery location.

### Use cases

- Monitor competitor pricing and product visibility across keyword search results on Amazon Italy.
- Track Prime badge availability and estimated delivery speed for relevant product listings.
- Collect ASINs matching specific search terms to fetch detailed product specs using the product API.
- Identify sponsored search placements versus organic search rankings for target search queries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-it/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "cavo camera raspberry pi 4 15 pin"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `deliver_to_italy` | boolean | No | Move the guest session's delivery location to Italy before reading the page (one extra request pair), so Italian offers, prices, delivery promises and Prime eligibility are shown. False keeps Amazon's default location for the leased exit (outside Italy: export catalogue, 'Amazon US' offers). |
| `page` | number | No | Page. |
| `query` | string | Yes | Search keywords, as typed in the Amazon.it search box. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 48,
  "country": "IT",
  "deliver_to_italy": true,
  "delivery_location": "Il tuo indirizzo di consegna: 26100",
  "has_more": true,
  "next_page": 2,
  "observed_at_ms": 1798473876400,
  "page": 1,
  "query": "cavo camera raspberry pi 4 15 pin",
  "results": [
    {
      "asin": "B0DQBHNT9C",
      "badge": null,
      "delivery_text": "Consegna GRATUITA sab, 2 gen sul tuo primo ordine idoneo",
      "image_url": "https://m.media-amazon.com/images/I/61iQbQpq2-L._AC_UL320_.jpg",
      "list_price": {
        "amount": 12.99,
        "currency": "EUR",
        "display": "12,99 €"
      },
      "price": {
        "amount": 9.99,
        "currency": "EUR",
        "display": "9,99 €"
      },
      "prime": false,
      "rating": 4.8,
      "rating_count": 11,
      "sponsored": false,
      "title": "ZDE 2 pezzi 30CM cavi per fotocamera CSI FPC per Raspberry Pi 5 Zero Zero W Ribbon Flex Extension Cable Adapter 15 Pin a 22 Pin",
      "url": "https://www.amazon.it/dp/B0DQBHNT9C"
    }
  ],
  "results_text": "1-48 dei 101 risultati in",
  "total_is_lower_bound": false,
  "total_results": 101,
  "url": "https://www.amazon.it/s?k=cavo+camera+raspberry+pi+4+15+pin&page=1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].asin` | The unique 10-character Amazon Standard Identification Number for the listing. |
| `results[].title` | The complete title of the product listing as displayed in the search results. |
| `results[].price` | The current selling price in EUR, including numeric amount, currency code, and formatted text. |
| `results[].list_price` | The original or struck-through reference price in EUR, which may be null if no discount applies. |
| `results[].rating` | The average customer review score on a 5-star scale. |
| `results[].rating_count` | The total number of customer reviews and ratings submitted for the product. |
| `results[].prime` | A boolean indicating whether the item is eligible for Amazon Prime shipping. |
| `results[].sponsored` | A boolean flag indicating whether the listing is a paid sponsored advertisement. |
| `results[].delivery_text` | The shipping estimate or cost text displayed to the shopper for the listing. |
| `results_text` | The total estimated count of listings matching the search query. |

### Notes

- Pagination is controlled using the `page` parameter up to a maximum limit of 20 pages.
- Setting `deliver_to_italy` to true sets an Italian postal address session to return domestic shipping rates, Prime eligibility, and local prices.
- To retrieve full catalog specifications or specific merchant buy-box details for a found ASIN, pass the ID to [amazon-it/product](product.md) or [amazon-it/offer](offer.md).
- Data comes from Amazon Italy and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-it/search.json`](../../../catalog/models/amazon-it/search.json) · Store page: https://www.sandbase.ai/model/amazon-it/search
