# Amazon Turkey Product Search API: pricing, parameters and code examples

`amazon-com-tr/search` · data API · Amazon Turkey · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-turkey.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-com-tr%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find ASINs by keyword or to list a category (node).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-tr%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-tr%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-com-tr/search", "query": "usb c dac"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-com-tr/search', {'query': 'usb c dac'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-com-tr/search", {
  "query": "usb c dac"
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
	result, err := c.Run(ctx, "amazon-com-tr/search", sandbase.Params{
		"query": "usb c dac",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-com-tr/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `node` | string |  | Browse-node id (rh=n:), e.g. 17471820031 for Kulaklıklar; from breadcrumbs or bestsellers subcategories. Pattern: ^[0-9]{1,20}$.  |
| `page` | number |  | Page.  |
| `sort` | string |  | Sort key (s=) as listed in the page's sort dropdown.  |
| `query` | string |  | Keywords (k=). Required unless node is given.  |
| `department` | string |  | Search alias (i=), e.g. electronics. Pattern: ^[a-z0-9-]{1,64}$.  |

## Details

This API retrieves a single page of search or category results from Amazon Turkey (Amazon.com.tr), returning product titles, prices in Turkish Lira (TRY), ratings, and ASINs. It requires either a search term via the query parameter or a category ID via the node parameter, and can be further filtered by department or sorted.

### Use cases

- Discover ASINs associated with specific search terms to query deeper product details.
- Track product prices and discounts across search result pages in Turkish Lira.
- List and monitor product listings within specific Amazon Turkey browse categories.
- Identify sponsored search placements versus organic listings for competitive analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-com-tr/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "usb c dac"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `department` | string | No | Search alias (i=), e.g. electronics. Pattern: ^[a-z0-9-]{1,64}$. |
| `node` | string | No | Browse-node id (rh=n:), e.g. 17471820031 for Kulaklıklar; from breadcrumbs or bestsellers subcategories. Pattern: ^[0-9]{1,20}$. |
| `page` | number | No | Page. |
| `query` | string | No | Keywords (k=). Required unless node is given. |
| `sort` | string | No | Sort key (s=) as listed in the page's sort dropdown. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 53,
  "country": "TR",
  "department": null,
  "has_more": true,
  "next_page": 2,
  "node": null,
  "observed_at_ms": 1798477265966,
  "page": 1,
  "query": "usb c dac",
  "result_text": "132 sonuç arasından 1-48 arası gösteriliyor. Aranan ürün: \"usb c dac\"",
  "results": [
    {
      "asin": "B0GHPRS8LM",
      "image_url": "https://m.media-amazon.com/images/I/51U4l4tN8eL._AC_UL320_.jpg",
      "list_price": null,
      "price": {
        "amount": 1199.9,
        "currency": "TRY",
        "display": "1.199,90 TL"
      },
      "rating": 4.1,
      "rating_count": 60,
      "sponsored": true,
      "title": "Klasse Type-C - 3.5 CX31993 MAX97220 Çip HiFi DAC Ses Kartı Kulaklık Kablosu (USB başlık)",
      "url": "https://www.amazon.com.tr/dp/B0GHPRS8LM"
    }
  ],
  "sort": null,
  "total_results": 132
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of product items returned on the current results page. |
| `total_results` | The estimated total count of matching products found for the query. |
| `results[].asin` | The unique Amazon Standard Identification Number identifying the product. |
| `results[].title` | The full product display title. |
| `results[].price.amount` | The current selling price as a numeric value in Turkish Lira. |
| `results[].list_price.amount` | The original reference or list price before discounts, or null if no discount applies. |
| `results[].rating` | The average customer review rating on a scale from 1.0 to 5.0. |
| `results[].rating_count` | The total number of customer ratings submitted for the product. |
| `results[].sponsored` | A boolean indicating whether the item is a paid advertisement placement. |

### Notes

- You must supply at least `query` or `node`; providing `node` alone generates a category listing.
- Use `next_page` to navigate paginated results when `has_more` is true.
- Extracted ASINs can be passed directly to [amazon-com-tr/product](product.md) or [amazon-com-tr/specifications](specifications.md) for detailed item data.
- Data comes from Amazon Turkey and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-com-tr/search.json`](../../../catalog/models/amazon-com-tr/search.json) · Store page: https://www.sandbase.ai/model/amazon-com-tr/search
