# Amazon México Best Sellers API: pricing, parameters and code examples

`amazon-com-mx/best-sellers` · data API · Amazon México · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-m-xico.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-com-mx%2Fbest-sellers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover top-selling ASINs in a category, then call product, offers or prices.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-mx%2Fbest-sellers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-mx%2Fbest-sellers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-com-mx/best-sellers", "category": "kitchen"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-com-mx/best-sellers', {'category': 'kitchen'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-com-mx/best-sellers", {
  "category": "kitchen"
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
	result, err := c.Run(ctx, "amazon-com-mx/best-sellers", sandbase.Params{
		"category": "kitchen",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-com-mx/best-sellers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `node` | string |  | Optional sub-category browse node, e.g. 9725827011. Pattern: ^[0-9]{1,20}$.  |
| `page` | number |  | Page.  |
| `category` | string | yes | Category slug from the best-sellers URL, e.g. kitchen, electronics, books. Pattern: ^[a-z0-9-]{1,60}$.  |

## Details

Returns best-seller rankings for Amazon México (amazon.com.mx) by category slug or optional sub-category browse node. Each page provides up to 50 ranked ASINs, with titles, ratings, and MXN prices included for the top 30 items per page.

### Use cases

- Discover top-selling ASINs in a category before retrieving full details via the product or offers endpoints.
- Monitor shifts in sales rank for competitor items within specific Mexican marketplace departments.
- Extract category-level sales leaders to prioritize inventory stocking and catalog expansion.
- Track average price points and rating thresholds of top-ranking products within a browse node.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-com-mx/best-sellers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category": "kitchen"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | Yes | Category slug from the best-sellers URL, e.g. kitchen, electronics, books. Pattern: ^[a-z0-9-]{1,60}$. |
| `node` | string | No | Optional sub-category browse node, e.g. 9725827011. Pattern: ^[0-9]{1,20}$. |
| `page` | number | No | Page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "kitchen",
  "count": 50,
  "country": "MX",
  "has_more": true,
  "items": [
    {
      "asin": "B0CFX3B9ZS",
      "image_url": "https://images-na.ssl-images-amazon.com/images/I/61Ml0FDoVML._AC_UL300_SR300,200_.jpg",
      "price": {
        "amount": 298,
        "currency": "MXN",
        "display": "$298.00"
      },
      "rank": 1,
      "rating": 4.7,
      "rating_count": 1568,
      "title": "RagaBasics, Set de 50 Ganchos Metalicos Cubiertos con Terciopelo, Perchas de Alta Calidad, Gancho con Rotacion 360°, Ganchos",
      "url": "https://www.amazon.com.mx/dp/B0CFX3B9ZS"
    }
  ],
  "next_page": 2,
  "node": null,
  "observed_at_ms": 1798473980513,
  "page": 1,
  "title": "Los productos más populares en Hogar y Cocina",
  "url": "https://www.amazon.com.mx/gp/bestsellers/kitchen"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category` | The requested Amazon category slug, such as kitchen or electronics. |
| `count` | Number of items returned on the current page, up to 50. |
| `has_more` | Boolean indicating whether an additional page of ranked items is available. |
| `items[].asin` | Amazon Standard Identification Number for the ranked product. |
| `items[].rank` | Numerical sales rank position of the product within the category or node. |
| `items[].title` | Product title as displayed on the category ranking page. |
| `items[].price.amount` | Numeric price value in Mexican Pesos (MXN). |
| `items[].rating` | Average star rating out of 5.0. |
| `items[].rating_count` | Total count of customer reviews and ratings. |
| `observed_at_ms` | Unix timestamp in milliseconds when the ranking data was captured. |

### Notes

- Rankings span up to 2 pages (100 total items); items ranked 31 to 50 on each page omit price, title, image, and rating fields due to page structure.
- The `category` parameter expects lowercase hyphenated slugs matching Amazon best-seller URLs, while `node` requires a numeric browse node ID string.
- Pass discovered ASINs into [amazon-com-mx/product](product.md) or [amazon-com-mx/offers](offers.md) to fetch complete item specifications, seller offers, or full descriptions.
- Data comes from Amazon México and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-com-mx/best-sellers.json`](../../../catalog/models/amazon-com-mx/best-sellers.json) · Store page: https://www.sandbase.ai/model/amazon-com-mx/best-sellers
