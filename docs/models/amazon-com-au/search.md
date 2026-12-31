# Amazon Australia Product Search API: pricing, parameters and code examples

`amazon-com-au/search` · data API · Amazon Australia · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-australia.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-com-au%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find Amazon.com.au products and their ASINs for a keyword; follow up with product or reviews.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-au%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-au%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-com-au/search", "query": "echo dot"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-com-au/search', {'query': 'echo dot'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-com-au/search", {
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
	result, err := c.Run(ctx, "amazon-com-au/search", sandbase.Params{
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

Same call via the path form: `POST /v1/api/amazon-com-au/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `query` | string | yes | Search keywords, as typed in the Amazon.com.au search box.  |
| `deliver_to_australia` | boolean |  | Set the anonymous session's delivery location to Sydney NSW 2000 before reading the page, so prices, offers, stock and delivery texts are those for an Australian address. false reads the page as the proxy's (US)…  |

## Details

Returns product search results from Amazon.com.au for a specified keyword query. Each request provides up to 48 listing cards containing ASINs, titles, AUD prices, review scores, delivery estimates, and search badges. It requires a text query and supports pagination across the first 20 pages.

### Use cases

- Discover Amazon Australia ASINs for specific product keywords to query detailed listing data.
- Track competitor search ranking positions and sponsored placements across keyword queries.
- Monitor product pricing in AUD and struck-through RRPs across category search terms.
- Verify product availability and estimated delivery dates shown to shoppers in Australia.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-com-au/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "echo dot"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `deliver_to_australia` | boolean | No | Set the anonymous session's delivery location to Sydney NSW 2000 before reading the page, so prices, offers, stock and delivery texts are those for an Australian address. false reads the page as the proxy's (US) location renders it. |
| `page` | number | No | Page. |
| `query` | string | Yes | Search keywords, as typed in the Amazon.com.au search box. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 48,
  "country": "AU",
  "delivery_location": "Sydney 2000",
  "has_more": true,
  "next_page": 2,
  "observed_at_ms": 1798473926419,
  "page": 1,
  "query": "echo dot",
  "results": [
    {
      "asin": "B09B8TGJST",
      "badge": "Amazon's Choice",
      "delivery_text": "FREE delivery Thu, 31 Dec",
      "image_url": "https://m.media-amazon.com/images/I/61QNi0jjlbL._AC_UL320_.jpg",
      "list_price": {
        "amount": null,
        "currency": null,
        "display": null
      },
      "price": {
        "amount": 129,
        "currency": "AUD",
        "display": "$129.00"
      },
      "prime": false,
      "rating": 4.6,
      "rating_count": 1560,
      "sponsored": false,
      "title": "Echo Dot (5th Gen) | Bluetooth smart speaker with big vibrant sound and Wi-Fi | Deep Sea Blue, with Alexa+ Early Access",
      "url": "https://www.amazon.com.au/dp/B09B8TGJST"
    }
  ],
  "url": "https://www.amazon.com.au/s?k=echo+dot&page=1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of product result cards returned in the current page response. |
| `delivery_location` | The postcode and city used to calculate shipping fees, availability, and delivery dates. |
| `has_more` | Boolean indicating whether additional pages of search results are available. |
| `results[].asin` | The 10-character Amazon Standard Identification Number identifying the product. |
| `results[].title` | The full product title displayed on the search result card. |
| `results[].price.amount` | The current selling price formatted as an integer or float. |
| `results[].price.currency` | The ISO currency code for the product price, such as AUD. |
| `results[].rating` | The average customer review rating out of 5 stars. |
| `results[].rating_count` | The total number of customer ratings submitted for the product. |
| `results[].sponsored` | Boolean indicating if the listing is an ad placement rather than an organic search result. |

### Notes

- Set `deliver_to_australia` to true to return shipping times and localized pricing for Sydney (NSW 2000).
- Pagination is controlled through the `page` parameter, supporting page numbers from 1 up to 20.
- You can use the extracted `results[].asin` identifiers with [amazon-com-au/product](product.md) for full item details or [amazon-com-au/reviews](reviews.md) for customer feedback.
- Data comes from Amazon Australia and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-com-au/search.json`](../../../catalog/models/amazon-com-au/search.json) · Store page: https://www.sandbase.ai/model/amazon-com-au/search
