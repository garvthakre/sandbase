# Slickdeals Category Deals API: pricing, parameters and code examples

`slickdeals/category-deals` · data API · Slickdeals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/slickdeals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=slickdeals%2Fcategory-deals#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browsing current deals in a product category, or when the user pastes a slickdeals.net category URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=slickdeals%2Fcategory-deals#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=slickdeals%2Fcategory-deals#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "slickdeals/category-deals", "category": "motherboard"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('slickdeals/category-deals', {'category': 'motherboard'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("slickdeals/category-deals", {
  "category": "motherboard"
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
	result, err := c.Run(ctx, "slickdeals/category-deals", sandbase.Params{
		"category": "motherboard",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/slickdeals/category-deals` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `category` | string | yes | Category slug (motherboard, tech, ssd, gift-card), a listing path such as /laptop-deals/, or a slickdeals.net listing URL.  |

## Details

This API retrieves active deal cards from the first page of a specified Slickdeals category listing. It accepts a category slug, path, or complete Slickdeals category URL. The response provides structured deal information, including numeric pricing, merchant names, vote counts, and status flags.

### Use cases

- Monitoring newly posted retail offers within specific hardware and tech categories.
- Resolving user-submitted Slickdeals category URLs into structured deal feeds.
- Tracking discount depths and list prices across merchants within a specific category.
- Filtering category-specific deals by frontpage status or community vote thresholds.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/slickdeals/category-deals" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category": "motherboard"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | Yes | Category slug (motherboard, tech, ssd, gift-card), a listing path such as /laptop-deals/, or a slickdeals.net listing URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "motherboard",
  "count": 26,
  "deals": [
    {
      "author": "CrazyHorse",
      "comments": 59,
      "expired": false,
      "frontpage": true,
      "id": "20554563",
      "image_url": "https://static.slickdealscdn.com/attachment/2/5/4/6/2/4/200x200/22992486.thumb",
      "list_price": 839.97,
      "list_price_text": "$839.97",
      "popular": false,
      "posted_at": "2026-12-18T14:35:13Z",
      "price": 499.99,
      "price_text": "$499.99",
      "store": "Micro Center",
      "title": "Micro Center: Intel Ultra 5 250K Plus + 32GB G.Skill DDR5 6000 + ASUS B860M mATX",
      "url": "https://slickdeals.net/f/20554563-b-m-micro-center-intel-core-ultra-5-32gb-ddr5-asus-b860m-499-99-cpu-ram-motherboard-bundle",
      "votes": 148
    }
  ],
  "observed_at_ms": 1798474157833,
  "source_url": "https://slickdeals.net/deals/motherboard/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `deals[].id` | Unique numeric thread identifier for the deal on Slickdeals. |
| `deals[].title` | Full text title of the deal listing. |
| `deals[].price` | Current promotional price represented as a numeric value. |
| `deals[].list_price` | Original reference or list price before the discount, as a numeric value. |
| `deals[].store` | Name of the retailer or merchant offering the deal. |
| `deals[].votes` | Net community score representing the upvotes minus downvotes. |
| `deals[].comments` | Total count of user comments posted on the deal thread. |
| `deals[].posted_at` | UTC date and time the deal was submitted, in ISO 8601 format. |
| `deals[].expired` | Boolean indicator that is true if the deal is no longer active. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the data was retrieved. |

### Notes

- The category parameter accepts a bare slug (such as "motherboard"), a listing path (such as "/laptop-deals/"), or a full slickdeals.net URL.
- Results are restricted to the deals present on the first page of the category listing.
- For arbitrary text queries rather than category-specific browsing, use [slickdeals/search-deals](search-deals.md).
- Individual deal details can be queried directly using thread IDs with [slickdeals/get-deal](get-deal.md).
- Data comes from Slickdeals and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/slickdeals/category-deals.json`](../../../catalog/models/slickdeals/category-deals.json) · Store page: https://www.sandbase.ai/model/slickdeals/category-deals
