# Amazon Canada Keyword Search API: pricing, parameters and code examples

`amazon-ca/search` · data API · Amazon Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-ca%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find ASINs for a keyword before calling product or offer; empty results (count 0) are a legitimate answer for an unknown query.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-ca%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-ca%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-ca/search", "query": "massage gun"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-ca/search', {'query': 'massage gun'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-ca/search", {
  "query": "massage gun"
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
	result, err := c.Run(ctx, "amazon-ca/search", sandbase.Params{
		"query": "massage gun",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-ca/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Result page, 1-20 (Amazon exposes no further pages). Default 1.  |
| `sort` | string |  | Optional sort order (`s=`).  |
| `query` | string | yes | Search keywords.  |
| `department` | string |  | Optional Amazon search alias (`i=`), e.g. `hpc` (health & personal care), `electronics`, `sporting`. Pattern: ^[a-z0-9_-]{1,60}$.  |

## Details

The Amazon Canada Search API executes search queries on amazon.ca and returns a paginated list of product result cards. It requires a keyword query and accepts optional filters for department aliases, sort criteria, and page numbering.

### Use cases

- Discovering product ASINs for search terms before fetching details from item-level endpoints.
- Tracking search rank positions and sponsored listing placements for target keywords.
- Monitoring competitive CAD pricing and discount margins directly from search result listings.
- Auditing Prime eligibility badges and estimated delivery arrival times across product categories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-ca/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "massage gun"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `department` | string | No | Optional Amazon search alias (`i=`), e.g. `hpc` (health & personal care), `electronics`, `sporting`. Pattern: ^[a-z0-9_-]{1,60}$. |
| `page` | number | No | Result page, 1-20 (Amazon exposes no further pages). Default 1. |
| `query` | string | Yes | Search keywords. |
| `sort` | string | No | Optional sort order (`s=`). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 48,
  "country": "CA",
  "has_more": true,
  "next_page": 2,
  "observed_at_ms": 1798473957384,
  "page": 1,
  "query": "massage gun",
  "results": [
    {
      "asin": "B0G4VZTFHG",
      "delivery_text": "FREE delivery Sat, Jan 2 Or fastest delivery Thu, Dec 31",
      "image_url": "https://m.media-amazon.com/images/I/61XpVnW1PqL._AC_UL320_.jpg",
      "list_price": {
        "amount": null,
        "currency": null,
        "display": null
      },
      "price": {
        "amount": 36.99,
        "currency": "CAD",
        "display": "$36.99"
      },
      "prime": false,
      "rating": 4.3,
      "ratings_count": 4238,
      "sponsored": false,
      "title": "AERLANG Massage Gun,Deep Tissue Massage Gun-Handheld Percussion Muscle Massager with 10 Speeds & 6 Heads with Carry Case for On The Go Usage, Rechargeable fo...",
      "url": "https://www.amazon.ca/dp/B0G4VZTFHG"
    }
  ],
  "results_text": "1-48 of over 30,000 results for \"massage gun\""
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of product results returned on the current page. |
| `has_more` | A boolean indicating whether additional pages of search results exist. |
| `results[].asin` | The Amazon Standard Identification Number uniquely identifying the product. |
| `results[].title` | The primary product title as displayed on the search results card. |
| `results[].price.amount` | The current item purchase price in CAD as a numeric value. |
| `results[].list_price.amount` | The original reference or strike-through list price in CAD, or null if unlisted. |
| `results[].rating` | The average customer review score on a 5-star scale. |
| `results[].ratings_count` | The total number of customer reviews and ratings submitted for the listing. |
| `results[].sponsored` | A boolean flag indicating if the search card is a paid advertisement. |
| `results[].delivery_text` | The estimated delivery timeline and shipping option text shown on the card. |

### Notes

- Pagination is limited to a maximum `page` value of 20.
- Unknown or unmatched queries return a valid response with a `count` of 0 and an empty `results` array.
- ASINs obtained from this endpoint can be passed to [amazon-ca/product](product.md) for full item specifications or [amazon-ca/offer](offer.md) for seller listings.
- Data comes from Amazon Canada and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-ca/search.json`](../../../catalog/models/amazon-ca/search.json) · Store page: https://www.sandbase.ai/model/amazon-ca/search
