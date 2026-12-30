# Amazon Turkey Bestsellers API: pricing, parameters and code examples

`amazon-com-tr/bestsellers` · data API · Amazon Turkey · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-turkey.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-com-tr%2Fbestsellers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover popular ASINs and browse-node ids per category.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-tr%2Fbestsellers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-tr%2Fbestsellers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-com-tr/bestsellers", "category": "electronics"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-com-tr/bestsellers', {'category': 'electronics'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-com-tr/bestsellers", {
  "category": "electronics"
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
	result, err := c.Run(ctx, "amazon-com-tr/bestsellers", sandbase.Params{
		"category": "electronics",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-com-tr/bestsellers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `node` | string |  | Sub-category browse node from a previous subcategories entry. Pattern: ^[0-9]{1,20}$.  |
| `category` | string | yes | Best-sellers category slug from the path, e.g. electronics. Pattern: ^[a-z0-9-]{1,64}$.  |

## Details

This API retrieves current best-seller product rankings from Amazon Turkey (amazon.com.tr) for a designated category slug and optional sub-category browse node. It returns ordered ASINs with titles, images, current prices, ratings, and navigation links for deeper sub-categories.

### Use cases

- Identify top-performing products and sales leaders within specific Turkish retail categories.
- Monitor competitive pricing and rank changes among high-velocity products on amazon.com.tr.
- Discover browse-node IDs to systematically crawl deeper sub-category hierarchies.
- Extract top ASINs to feed into [amazon-com-tr/product](product.md) for full catalog attributes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-com-tr/bestsellers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category": "electronics"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | Yes | Best-sellers category slug from the path, e.g. electronics. Pattern: ^[a-z0-9-]{1,64}$. |
| `node` | string | No | Sub-category browse node from a previous subcategories entry. Pattern: ^[0-9]{1,20}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "electronics",
  "count": 30,
  "country": "TR",
  "items": [
    {
      "asin": "B0CK193FMN",
      "image_url": "https://images-eu.ssl-images-amazon.com/images/I/813nLWCz3oL._AC_UL300_SR300,200_.jpg",
      "price": {
        "amount": 239.9,
        "currency": "TRY",
        "display": "239,90 TL"
      },
      "rank": 1,
      "rating": 4.1,
      "rating_count": 4227,
      "title": "URUCHI Ekran Koruyucu iPhone 17e / 16e / 14/13 Pro / 13 İle Uyumlu PREMIUM Hizalama Aparatlı ve Takılırken Camın Altında Toz Bırakmayan Darbelere Karşı Ekstr...",
      "url": "https://www.amazon.com.tr/dp/B0CK193FMN"
    }
  ],
  "node": null,
  "observed_at_ms": 1798474052458,
  "subcategories": [
    {
      "name": "Bilgisayarlar, Bileşenleri ve Aksesuarları",
      "node": "13709879031",
      "url": "https://www.amazon.com.tr/gp/bestsellers/electronics/13709879031/ref=zg_bs_nav_electronics_1"
    }
  ],
  "title": "Çok Satanlar",
  "url": "https://www.amazon.com.tr/gp/bestsellers/electronics"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category` | The requested category slug from the best-sellers URL path. |
| `node` | The sub-category browse node ID queried, or null if viewing top-level category rankings. |
| `items[].rank` | The product's current numerical sales rank within the specified category or node. |
| `items[].asin` | The unique 10-character Amazon Standard Identification Number for the item. |
| `items[].price.amount` | The product's listed selling price represented as a numeric decimal. |
| `items[].price.currency` | The three-letter ISO currency code, such as TRY. |
| `items[].rating` | The average customer review score on a 5-point scale. |
| `items[].rating_count` | The total number of customer reviews submitted for the product. |
| `subcategories[].node` | The numerical browse-node identifier used to query best sellers within that specific sub-category. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the best-seller data was gathered. |

### Notes

- The `category` parameter accepts lowercase alphanumeric strings and hyphens up to 64 characters (e.g., 'electronics').
- To navigate deeper into sub-categories, pass values from `subcategories[].node` as the `node` parameter in subsequent requests.
- Use discovered product identifiers with [amazon-com-tr/product](product.md) to extract full descriptions, specifications, and availability details.
- Data comes from Amazon Turkey and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-com-tr/bestsellers.json`](../../../catalog/models/amazon-com-tr/bestsellers.json) · Store page: https://www.sandbase.ai/model/amazon-com-tr/bestsellers
