# Amazon Australia Bestsellers API: pricing, parameters and code examples

`amazon-com-au/bestsellers` · data API · Amazon Australia · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-australia.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-com-au%2Fbestsellers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List the current best-selling products of an Amazon.com.au department or browse node.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-au%2Fbestsellers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-au%2Fbestsellers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-com-au/bestsellers", "department": "electronics"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-com-au/bestsellers', {'department': 'electronics'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-com-au/bestsellers", {
  "department": "electronics"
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
	result, err := c.Run(ctx, "amazon-com-au/bestsellers", sandbase.Params{
		"department": "electronics",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-com-au/bestsellers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | HTTPS amazon.com.au Best Sellers URL (/gp/bestsellers/<department>[/<node>] or /Best-Sellers-.../zgbs/<department>[/<node>]). Supply this, or department.  |
| `node` | string |  | Browse node id of a sub-category inside department, such as 7058119051 for Headphones, Earbuds & Accessories. Omit for the department's own list. Pattern: ^[0-9]{1,15}$.  |
| `page` | number |  | Each list has 2 pages of 50 ranks.  |
| `department` | string |  | Best Sellers department slug as it appears in the list URL, such as electronics, books or kitchen. Pattern: ^[a-z0-9-]{1,60}$.  |
| `deliver_to_australia` | boolean |  | Set the anonymous session's delivery location to Sydney NSW 2000 before reading the page, so prices, offers, stock and delivery texts are those for an Australian address. false reads the page as the proxy's (US)…  |

## Details

Returns a page of Amazon Australia Best Sellers rankings for a specified department or browse node, including product ASINs, titles, AUD prices, and review metrics. It also provides category breadcrumb paths and available subcategories. Requests accept either an Amazon.com.au Best Sellers URL or a department slug with an optional node identifier.

### Use cases

- Track top-selling items across specific Amazon.com.au categories over time.
- Discover trending subcategories and navigate browse node hierarchies.
- Monitor competitive pricing and review counts within Australian retail niches.
- Extract top ASINs to feed into detailed product data enrichment workflows.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-com-au/bestsellers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"department": "electronics"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `deliver_to_australia` | boolean | No | Set the anonymous session's delivery location to Sydney NSW 2000 before reading the page, so prices, offers, stock and delivery texts are those for an Australian address. false reads the page as the proxy's (US) location renders it. |
| `department` | string | No | Best Sellers department slug as it appears in the list URL, such as electronics, books or kitchen. Pattern: ^[a-z0-9-]{1,60}$. |
| `node` | string | No | Browse node id of a sub-category inside department, such as 7058119051 for Headphones, Earbuds & Accessories. Omit for the department's own list. Pattern: ^[0-9]{1,15}$. |
| `page` | number | No | Each list has 2 pages of 50 ranks. |
| `url` | string | No | HTTPS amazon.com.au Best Sellers URL (/gp/bestsellers/<department>[/<node>] or /Best-Sellers-.../zgbs/<department>[/<node>]). Supply this, or department. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "breadcrumbs": [],
  "category": {
    "department": "electronics",
    "name": "Electronics",
    "node": null,
    "url": "https://www.amazon.com.au/gp/bestsellers/electronics"
  },
  "count": 50,
  "country": "AU",
  "delivery_location": "Sydney 2000",
  "has_more": true,
  "next_page": 2,
  "observed_at_ms": 1798477190468,
  "page": 1,
  "results": [
    {
      "asin": "B0FJL4YW73",
      "image_url": "https://images-fe.ssl-images-amazon.com/images/I/71gMwixOfmL._AC_UL300_SR300,200_.jpg",
      "price": {
        "amount": 10.19,
        "currency": "AUD",
        "display": "$10.19"
      },
      "rank": 1,
      "rating": 4.6,
      "rating_count": 295403,
      "title": "JETech for iPhone 18 Pro Max/17 Pro Max Screen Protector, 3-Pack | 9H Tempered Glass, HD Clear, Anti-Scratch Protection, Easy Installation Tool",
      "url": "https://www.amazon.com.au/dp/B0FJL4YW73"
    }
  ],
  "subcategories": [
    {
      "name": "Headphones, Earbuds & Accessories",
      "node": "7058119051",
      "url": "https://www.amazon.com.au/gp/bestsellers/electronics/7058119051"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of ranking positions returned in the response page. |
| `results[].rank` | The numerical Best Sellers rank of the product within the category, starting at 1. |
| `results[].asin` | The 10-character Amazon Standard Identification Number identifying the item. |
| `results[].title` | The display name of the product, which may be null for non-rendered lower-tier ranks on the page. |
| `results[].price.amount` | The numeric price value in AUD. |
| `results[].rating` | The average customer review score on a 5-point scale. |
| `results[].rating_count` | The total number of customer reviews submitted for the product. |
| `subcategories[].node` | The browse node identifier string for a child subcategory. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the page data was retrieved. |

### Notes

- Each list contains up to two pages of 50 ranks each; approximately 30 ranks per page include complete metadata, while remaining positions return only rank and ASIN.
- Specify either a full Amazon.com.au Best Sellers URL in `url` or a category slug in `department` (with an optional browse node in `node`).
- Setting `deliver_to_australia` to true localizes pricing and availability to Sydney 2000 instead of default server locations.
- To retrieve complete product details for items that only return an ASIN, query [amazon-com-au/product](product.md).
- Data comes from Amazon Australia and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-com-au/bestsellers.json`](../../../catalog/models/amazon-com-au/bestsellers.json) · Store page: https://www.sandbase.ai/model/amazon-com-au/bestsellers
