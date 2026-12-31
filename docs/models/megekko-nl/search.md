# Megekko Product Search API: pricing, parameters and code examples

`megekko-nl/search` · data API · Megekko · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/megekko.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=megekko-nl%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search the Megekko catalog by keyword and page number. Get matching products with names, identifiers, category paths, and stock availability details.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=megekko-nl%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=megekko-nl%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "megekko-nl/search", "query": "samsung 990 pro"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('megekko-nl/search', {'query': 'samsung 990 pro'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("megekko-nl/search", {
  "query": "samsung 990 pro"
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
	result, err := c.Run(ctx, "megekko-nl/search", sandbase.Params{
		"query": "samsung 990 pro",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/megekko-nl/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Result page (default 1); pass the previous next_page. Each further page costs one more upstream request, so pages stop at 10.  |
| `query` | string | yes | Search keywords.  |

## Details

The Megekko Search API performs keyword searches across the Megekko product catalog, returning matching items page by page. It accepts search terms such as product names, part numbers, or models alongside an optional page number. Each result includes product names, identifiers, category paths, prices in EUR, and stock availability details.

### Use cases

- Look up current prices and stock statuses for hardware components using part numbers or model names.
- Monitor inventory availability and delivery lead times across specific product lines on Megekko.
- Map search keywords to specific Megekko product IDs for detailed downstream tracking.
- Compare competitive catalog pricing for consumer electronics against current Dutch retail listings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/megekko-nl/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "samsung 990 pro"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Result page (default 1); pass the previous next_page. Each further page costs one more upstream request, so pages stop at 10. |
| `query` | string | Yes | Search keywords. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "country": "NL",
  "currency": "EUR",
  "has_more": true,
  "language": "nl",
  "next_page": 2,
  "observed_at_ms": 1798474483988,
  "page": 1,
  "query": "samsung 990 pro",
  "results": [
    {
      "category_path": [
        "Computer"
      ],
      "delivery_text": "1 dag (dinsdag)",
      "image_url": "https://www.megekko.nl/productimg/293096/mini/1_Samsung-990-PRO-2TB-M-2-SSD.jpg",
      "in_stock": true,
      "name": "Samsung 990 PRO 2TB M.2 SSD",
      "price": {
        "amount": 449,
        "currency": "EUR"
      },
      "product_id": "293096",
      "promo": null,
      "reference_price": null,
      "stock_text": "Uit eigen voorraad leverbaar. Levertijd: 1 dag (dinsdag)",
      "url": "https://www.megekko.nl/product/5093/293096/SSD-M-2/Samsung-990-PRO-2TB-M-2-SSD"
    }
  ],
  "total_results": 8010
}
```

### Response fields

| Field | Meaning |
|---|---|
| `query` | The search keyword string submitted in the request. |
| `page` | The current page number returned in the response. |
| `next_page` | The integer page number to request for the next batch of results, or null if there are no more pages. |
| `total_results` | The total number of items matching the query across the entire catalog. |
| `results[].product_id` | The unique Megekko identifier string for the item. |
| `results[].name` | The full commercial product name. |
| `results[].price.amount` | The selling price of the item expressed as a decimal or integer in EUR. |
| `results[].in_stock` | A boolean indicating whether the product is currently in stock. |
| `results[].delivery_text` | The estimated delivery timeframe text provided by the store in Dutch. |
| `results[].category_path[]` | An ordered array of category names representing the site breadcrumb hierarchy. |

### Notes

- Pagination is handled via the page parameter, which supports a maximum value of 10.
- Queries accept Dutch or English keywords, specific part numbers, and manufacturer model identifiers.
- Search results do not include product reviews or ratings; use [megekko-nl/product](product.md) to fetch review scores and full product specifications.
- Data comes from Megekko and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/megekko-nl/search.json`](../../../catalog/models/megekko-nl/search.json) · Store page: https://www.sandbase.ai/model/megekko-nl/search
