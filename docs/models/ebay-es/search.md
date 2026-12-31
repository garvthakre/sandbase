# eBay Spain listings Keyword Search API: pricing, parameters and code examples

`ebay-es/search` · data API · eBay Spain listings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ebay-spain-listings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ebay-es%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You want listings on eBay.es matching keywords, optionally new or used, Buy It Now or auction, sorted by price or recency.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ebay-es%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ebay-es%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ebay-es/search", "query": "lego 75375"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ebay-es/search', {'query': 'lego 75375'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ebay-es/search", {
  "query": "lego 75375"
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
	result, err := c.Run(ctx, "ebay-es/search", sandbase.Params{
		"query": "lego 75375",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ebay-es/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Results page, 1-based  |
| `sort` | string |  | Sort order  |
| `query` | string | yes | Search keywords  |
| `condition` | string |  | Condition.  |
| `buying_format` | string |  | Buying format.  |

## Details

This API retrieves a page of listing search results directly from eBay Spain (ebay.es) based on keyword queries. It returns item summaries including title, item ID, price details, shipping terms, seller classification, and listing format attributes. It requires a search keyword and accepts optional filters for condition, buying format, sort order, and page number.

### Use cases

- Monitor competitive pricing and shipping fees for specific product models on ebay.es.
- Track newly listed items matching search keywords to spot deals or inventory changes.
- Differentiate between private and professional sellers for market research.
- Discover item IDs to fetch deeper listing details through related endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ebay-es/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "lego 75375"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `buying_format` | string | No | Buying format. |
| `condition` | string | No | Condition. |
| `page` | number | No | Results page, 1-based |
| `query` | string | Yes | Search keywords |
| `sort` | string | No | Sort order |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 27,
  "has_next_page": true,
  "observed_at_ms": 1798473101209,
  "page": 1,
  "query": "lego 75375",
  "results": [
    {
      "attributes": [
        "¡Cómpralo ya!"
      ],
      "bids": null,
      "condition": "Totalmente nuevo",
      "image_url": "https://i.ebayimg.com/images/g/9tEAAOSwLrhnTeIo/s-l300.jpg",
      "item_id": "326359190949",
      "price": {
        "currency": "EUR",
        "text": "75,00 EUR",
        "value": 75
      },
      "seller_type": "Vendedor profesional",
      "shipping": "+ 3,50 EUR de envío",
      "time_left": null,
      "title": "LEGO Star wars Millennium Falcon 75375 / Vaisseau spatial Enfant NOEL",
      "top_rated_seller": false,
      "url": "https://www.ebay.es/itm/326359190949"
    }
  ],
  "total": 395,
  "total_text": "395 resultados"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of listing items returned in the current response page. |
| `has_next_page` | Boolean flag indicating whether further pages of results are available. |
| `results[].item_id` | The unique numerical identifier string for the listing on eBay. |
| `results[].title` | The display title of the listed item. |
| `results[].price.value` | The numerical listing price as a float in the listed currency. |
| `results[].price.currency` | The three-letter ISO currency code representing the price, such as EUR. |
| `results[].seller_type` | The classification of the seller, such as 'Vendedor profesional' or 'Vendedor particular'. |
| `results[].shipping` | The text description of the shipping cost and destination rules. |
| `results[].bids` | The current bid count for auction listings, or null if the item is fixed-price. |
| `total` | The total number of listings found matching the search criteria across all pages. |

### Notes

- Pagination uses 1-based indexing passed via the `page` parameter, with `has_next_page` showing if more pages exist.
- Auction-specific fields like `bids` and `time_left` return `null` for fixed-price Buy It Now listings.
- Search cards do not return the seller's username; use [ebay-es/listing](listing.md) with the returned `item_id` to retrieve detailed seller identity.
- Data comes from eBay Spain listings and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ebay-es/search.json`](../../../catalog/models/ebay-es/search.json) · Store page: https://www.sandbase.ai/model/ebay-es/search
