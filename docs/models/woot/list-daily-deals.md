# Woot List Daily Deals API: pricing, parameters and code examples

`woot/list-daily-deals` · data API · Woot · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/woot.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=woot%2Flist-daily-deals#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

The user asks what Woot's deal of the day is, or what is featured on Woot today.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=woot%2Flist-daily-deals#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=woot%2Flist-daily-deals#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "woot/list-daily-deals"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('woot/list-daily-deals', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("woot/list-daily-deals", {});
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
	result, err := c.Run(ctx, "woot/list-daily-deals", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/woot/list-daily-deals` with the body above minus `model`.

## Details

This API returns the current featured daily deals across all Woot storefronts, including the main Woot homepage and category-specific sites like Shirt and Sellout. It requires no input parameters and returns deal metadata, pricing ranges, and expiration timestamps.

### Use cases

- Display the primary deal of the day on an e-commerce aggregation dashboard.
- Monitor featured daily discounts across specialized Woot sub-sites such as Shirt.Woot.
- Alert users when a newly featured daily event launches at the start of a Woot business day.
- Extract direct product URLs and price ranges for featured promotions to track price changes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/woot/list-daily-deals" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "deals": [
    {
      "event_ends_at": "2026-12-29T06:00:00Z",
      "event_slug": "personal-care-from-tom-ford-laneige-and-more",
      "event_type": "DailyEvent",
      "is_main_daily": true,
      "offer": {
        "category": null,
        "condition": null,
        "discount_percent": null,
        "ends_at": "2026-12-29T06:00:00Z",
        "image_url": "https://d3gqasl9vmjfd8.cloudfront.net/ba6e9030-b52a-41d4-8894-a22c2a1cccb4.jpg",
        "is_woot_off": false,
        "item_count": 2,
        "list_price": null,
        "offer_id": "9b3418ff-dc07-460b-9b72-bbf84d496db3",
        "percent_remaining": null,
        "rating": null,
        "review_count": null,
        "sale_price": 12.99,
        "sale_price_max": 363.99,
        "site": "www.woot.com",
        "slug": "personal-care-from-tom-ford-laneige-and-more",
        "sold_out": false,
        "title": "Personal Care from Tom Ford, Laneige and More!",
        "url": "https://www.woot.com/offers/personal-care-from-tom-ford-laneige-and-more"
      },
      "site": "www.woot.com",
      "site_name": "Woot"
    }
  ],
  "observed_at_ms": 1798474270725
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of daily deal events returned in the response array. |
| `deals[].is_main_daily` | A boolean indicating whether the item is the primary front-page daily deal for Woot. |
| `deals[].site_name` | The display name of the specific Woot site hosting the deal, such as 'Woot' or 'Shirt.Woot'. |
| `deals[].event_ends_at` | The ISO 8601 UTC timestamp indicating when the daily deal event expires. |
| `deals[].offer.offer_id` | The unique UUID identifier for the featured offer. |
| `deals[].offer.sale_price` | The minimum sale price available in the deal event. |
| `deals[].offer.sale_price_max` | The maximum sale price available for items within the deal event. |
| `deals[].offer.sold_out` | A boolean flag indicating whether the featured offer is completely sold out. |
| `deals[].offer.url` | The direct web URL to the offer page on Woot. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the deal data was captured. |

### Notes

- The request takes an empty JSON object `{}` with no query parameters or pagination controls.
- Fields such as `discount_percent`, `list_price`, and `rating` can be null when multi-item events do not define a single fixed value.
- To look up full inventory or detailed specifications for a specific `offer_id`, use woot/get-offer.
- Data comes from Woot and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/woot/list-daily-deals.json`](../../../catalog/models/woot/list-daily-deals.json) · Store page: https://www.sandbase.ai/model/woot/list-daily-deals
