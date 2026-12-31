# Alternate NL Product Search API: pricing, parameters and code examples

`alternate-nl/search` · data API · Alternate NL · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/alternate-nl.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=alternate-nl%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Finding products, prices and stock at the Dutch Alternate webshop from a keyword, brand, model, EAN or part number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=alternate-nl%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=alternate-nl%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "alternate-nl/search", "query": "ssd"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('alternate-nl/search', {'query': 'ssd'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("alternate-nl/search", {
  "query": "ssd"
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
	result, err := c.Run(ctx, "alternate-nl/search", sandbase.Params{
		"query": "ssd",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/alternate-nl/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Result page, 24 products per page; pass the previous next_page.  |
| `query` | string | yes | Search terms, Dutch or English, a brand, model, EAN/GTIN-13 or manufacturer part number. A 12-digit UPC-A is also looked up as the 13-digit EAN the site indexes. An exact article number returns that one product.  |

## Details

This API searches the Dutch Alternate webshop catalogue and returns paginated product listings. It requires a search query string, which can be a keyword, brand, model, part number, EAN, or Alternate article number, with an optional page parameter.

### Use cases

- Monitor product prices and list price discounts on Alternate NL for hardware categories.
- Track warehouse stock availability and delivery statuses for specific consumer electronics.
- Resolve EANs, UPCs, or manufacturer part numbers to Alternate internal article numbers.
- Build product discovery or comparison features targeting the Dutch electronics retail market.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/alternate-nl/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "ssd"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Result page, 24 products per page; pass the previous next_page. |
| `query` | string | Yes | Search terms, Dutch or English, a brand, model, EAN/GTIN-13 or manufacturer part number. A 12-digit UPC-A is also looked up as the 13-digit EAN the site indexes. An exact article number returns that one product. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 24,
  "country": "NL",
  "currency": "EUR",
  "language": "nl",
  "next_page": 2,
  "observed_at_ms": 1798474510497,
  "page": 1,
  "query": "ssd",
  "results": [
    {
      "article_number": "100074097",
      "availability": "Op voorraad",
      "brand": "Lexar",
      "highlights": [
        "Capaciteit: 1 TB"
      ],
      "image_url": "https://www.alternate.nl/p/200x200/7/9/Lexar_NQ790_1_TB_SSD@@100074097.jpg",
      "in_stock": true,
      "list_price": null,
      "name": "NQ790 1 TB SSD",
      "price": 139.9,
      "rating": 5,
      "rating_count": 3,
      "subtitle": "Zwart/grijs, PCIe 4.0 x4, NVMe 1.4, M.2 2280",
      "url": "https://www.alternate.nl/Lexar/NQ790-1-TB-SSD/html/product/100074097"
    }
  ],
  "total": 974
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of products matching the search query across all pages. |
| `next_page` | Page number to pass in subsequent requests to retrieve the next set of results, or null if on the last page. |
| `results[].article_number` | Alternate's unique product identifier as a string. |
| `results[].price` | Current selling price in EUR. |
| `results[].list_price` | Original reference or struck-through price in EUR, or null if no discount is active. |
| `results[].in_stock` | Boolean indicating whether the item is currently available in stock. |
| `results[].availability` | Dutch stock and delivery status string, such as 'Op voorraad'. |
| `results[].highlights` | Array of bulleted key product specifications in Dutch. |
| `results[].rating` | Customer review rating score. |
| `results[].rating_count` | Total number of customer reviews submitted for the product. |

### Notes

- Results return up to 24 products per page; use the value of next_page to request subsequent pages.
- Searching by an exact Alternate article number returns only that matching single product.
- 12-digit UPC-A inputs are automatically converted and looked up as 13-digit EANs.
- To retrieve full technical specifications for a single item from the results, query the [alternate-nl/product](product.md) API.
- Data comes from Alternate NL and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/alternate-nl/search.json`](../../../catalog/models/alternate-nl/search.json) · Store page: https://www.sandbase.ai/model/alternate-nl/search
