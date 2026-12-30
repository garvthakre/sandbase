# DealSea List Category Deals API: pricing, parameters and code examples

`dealsea/list-category-deals` · data API · DealSea · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dealsea.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dealsea%2Flist-category-deals#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For deals in a product area (electronics, laptops, TVs, shoes, kitchen ...).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dealsea%2Flist-category-deals#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dealsea%2Flist-category-deals#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dealsea/list-category-deals", "category": "electronics"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dealsea/list-category-deals', {'category': 'electronics'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dealsea/list-category-deals", {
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
	result, err := c.Run(ctx, "dealsea/list-category-deals", sandbase.Params{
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

Same call via the path form: `POST /v1/api/dealsea/list-category-deals` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A dealsea.com/<Category>/b?node=<id> URL.  |
| `page` | number |  | 1-based page number.  |
| `category` | string |  | Category slug from dealsea.com/categories.  |

## Details

This API retrieves a paginated list of deals posted under a specific DealSea product category, sorted newest first. Requests require either a category slug such as "electronics" or a direct category page URL, along with an optional page number.

### Use cases

- Track newly posted discounts in a dedicated category like electronics or laptops.
- Populate category-specific deal feeds on a shopping or deal-aggregation site.
- Monitor price drops and gift card promotions across competitor stores within a specific merchandise vertical.
- Ingest structured deal descriptions and coupon codes for product alerts filtered by department.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dealsea/list-category-deals" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category": "electronics"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Category slug from dealsea.com/categories. |
| `page` | number | No | 1-based page number. |
| `url` | string | No | A dealsea.com/<Category>/b?node=<id> URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "electronics",
  "count": 50,
  "deals": [
    {
      "comments_count": 0,
      "coupon_code": null,
      "deal_id": "2001145",
      "description": "Amazon has Meta Glasses, Adventurer AI Glasses Gen 3 + $50 Amazon Gift Card for $254. Shipping is free.",
      "image_url": "https://i.dealsea.com/images/prod/26/12/1798464694641.jpg",
      "price": 254,
      "price_text": "$254 + $50 Amazon Gift Card",
      "store": "Amazon",
      "title": "Meta Glasses, Adventurer AI Glasses Gen 3",
      "url": "https://dealsea.com/view-deal/2001145"
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798477176820,
  "page": 1,
  "query": null,
  "source_url": "https://dealsea.com/deals/b?node=31",
  "title": "Electronics",
  "total_count": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category` | The category slug supplied in the request or parsed from the source URL. |
| `count` | The number of deal items returned on the current page, up to 50. |
| `deals[].deal_id` | The unique numeric identifier for the deal on DealSea, represented as a string. |
| `deals[].title` | The headline title of the discounted product. |
| `deals[].price` | The parsed numeric price of the item, or null if unparsed. |
| `deals[].price_text` | The raw price string from the posting, which may include bundle details or gift card additions. |
| `deals[].store` | The retailer offering the deal, or null if unspecified. |
| `deals[].url` | The direct URL to the deal page on dealsea.com. |
| `next_page` | The 1-based index for the next page of results, or null if no further pages exist. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the category data was retrieved. |

### Notes

- You can specify the target category using either the `category` slug or the full `url` parameter.
- Pagination uses 1-based numbering via the `page` parameter, returning up to 50 deals per page.
- Individual deal attributes such as `coupon_code` and `store` can be null depending on the deal post.
- To retrieve full details for a single item returned in this list, use [dealsea/get-deal](get-deal.md) with the `deal_id`.
- Data comes from DealSea and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dealsea/list-category-deals.json`](../../../catalog/models/dealsea/list-category-deals.json) · Store page: https://www.sandbase.ai/model/dealsea/list-category-deals
