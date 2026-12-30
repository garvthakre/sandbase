# Steel City Collectibles List Group Breaks API: pricing, parameters and code examples

`steelcitycollectibles/list-group-breaks` · data API · Steel City Collectibles · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/steel-city-collectibles.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=steelcitycollectibles%2Flist-group-breaks#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For live or upcoming group breaks rather than sealed product.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=steelcitycollectibles%2Flist-group-breaks#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=steelcitycollectibles%2Flist-group-breaks#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "steelcitycollectibles/list-group-breaks"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('steelcitycollectibles/list-group-breaks', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("steelcitycollectibles/list-group-breaks", {});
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
	result, err := c.Run(ctx, "steelcitycollectibles/list-group-breaks", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/steelcitycollectibles/list-group-breaks` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Result page, 1-based. Use `next_page` from the previous output to continue.  |

## Details

Returns a paginated list of upcoming and live group break products from the Steel City Break Room, including spot pricing, remaining availability, break dates, and breaker assignments. It also returns available category and department facet filters. The endpoint accepts an optional 1-based page number.

### Use cases

- Monitor remaining spot inventory across live and scheduled group breaks.
- Track spot pricing changes and active discounts across sports and entertainment card breaks.
- Display upcoming break schedules grouped by assigned breaker and target date.
- Discover new group break product slugs to fetch detailed break rules and item descriptions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/steelcitycollectibles/list-group-breaks" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Result page, 1-based. Use `next_page` from the previous output to continue. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 24,
  "filters": [
    {
      "key": "department",
      "name": "Department",
      "options": [
        {
          "active": false,
          "code": "1",
          "name": "Baseball Cards"
        }
      ]
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798474483703,
  "page": 1,
  "products": [
    {
      "available": 2,
      "break_date": "Mon, Dec. 28th",
      "breaker": {
        "location": "juniper",
        "name": "Steve_R"
      },
      "category": null,
      "configuration": "group_break",
      "id": 448002,
      "image": "https://www.steelcitycollectibles.com/storage/img/uploads/products/medium/26StadiumClubFB18001105.jpeg",
      "in_stock": true,
      "is_clearance": false,
      "is_group_break": true,
      "is_new": false,
      "list_price": null,
      "on_sale": false,
      "presale": false,
      "price": 159.95,
      "regular_price": 159.95,
      "release_date": null,
      "reward_redemption_only": false,
      "sale_price": null,
      "sale_start": null,
      "slug": "2026-topps-stadium-club-football-hobby-12-box-case-pyt-group-break-2-steve-remaining-temas-prices-reduced",
      "sport": "football",
      "title": "2026 Topps Stadium Club Football Hobby 12-Box Case PYT Group Break #2 - Steve (Remaining Temas Prices Reduced)",
      "url": "https://www.steelcitycollectibles.com/i/2026-topps-stadium-club-football-hobby-12-box-case-pyt-group-break-2-steve-remaining-temas-prices-reduced"
    }
  ],
  "source_url": "https://www.steelcitycollectibles.com/steel-city-break-room",
  "total_pages": 3,
  "total_results": 49
}
```

### Response fields

| Field | Meaning |
|---|---|
| `page` | The current page number of the returned results. |
| `next_page` | The next 1-based page number to request, or null if on the final page. |
| `total_results` | Total count of group break products matching the listing. |
| `products[].id` | Unique numeric identifier for the group break product. |
| `products[].slug` | URL slug for the break, used to look up full item details. |
| `products[].price` | Current purchase price for a break spot in USD. |
| `products[].available` | Number of remaining unsold spots available for purchase. |
| `products[].break_date` | Scheduled date string for when the break is set to occur. |
| `products[].breaker.name` | Username or handle of the breaker assigned to open the product. |
| `filters[].options[].code` | Identifier code for a facet filter option, such as a department ID or category key. |

### Notes

- Pagination is 1-based and controlled via the `page` request parameter; use `next_page` to fetch subsequent batches until it is null.
- Each entry in `products[]` represents an individual group break; pass its `slug` into [steelcitycollectibles/get-product](get-product.md) to retrieve full checklists, rules, and specifications.
- The `filters[]` array lists available search facets such as `department` and `category`, though options arrays may be empty if no sub-options exist for a facet.
- Data comes from Steel City Collectibles and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/steelcitycollectibles/list-group-breaks.json`](../../../catalog/models/steelcitycollectibles/list-group-breaks.json) · Store page: https://www.sandbase.ai/model/steelcitycollectibles/list-group-breaks
