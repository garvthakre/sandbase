# RedFlagDeals Hot Deals API: pricing, parameters and code examples

`redflagdeals/hot-deals` · data API · RedFlagDeals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/redflagdeals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=redflagdeals%2Fhot-deals#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browsing current Canadian deals, coupon threads or freebies.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=redflagdeals%2Fhot-deals#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=redflagdeals%2Fhot-deals#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "redflagdeals/hot-deals"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('redflagdeals/hot-deals', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("redflagdeals/hot-deals", {});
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
	result, err := c.Run(ctx, "redflagdeals/hot-deals", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/redflagdeals/hot-deals` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page.  |
| `forum` | string |  | Forum to read.  |
| `per_page` | number |  | Items per page (the API accepts 6 to 40).  |

## Details

This API retrieves a list of forum threads from RedFlagDeals, sorted with pinned or sponsored topics first, followed by recent community activity. It accepts optional parameters to choose a specific deal forum, navigate page numbers, and configure the number of items per page. The returned data includes thread metadata such as pricing, dealer names, voting metrics, view counts, and external deal URLs.

### Use cases

- Monitor newly posted and recently active Canadian discount threads.
- Track promotional campaigns and deals offered by specific retailers like Best Buy or Costco.
- Collect thread identifiers to fetch full discussion contents using redflagdeals/get-deal.
- Aggregate expiring retail promotions and coupons across designated forum categories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/redflagdeals/hot-deals" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `forum` | string | No | Forum to read. |
| `page` | number | No | 1-based page. |
| `per_page` | number | No | Items per page (the API accepts 6 to 40). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "forum": "hot_deals",
  "forum_id": 9,
  "next_page": 2,
  "observed_at_ms": 1798474288018,
  "page": 1,
  "source_url": "https://forums.redflagdeals.com/api/topics?forum_id=9&per_page=20&page=1",
  "topics": [
    {
      "author": "RedFlagDeals.com",
      "deal_url": "https://pubads.g.doubleclick.net/gampad/clk?id=7531588559&iu=/1030735/redflagdeals",
      "dealer": "Best Buy",
      "expires_at": "2026-12-31",
      "forum": "hot_deals",
      "forum_id": 9,
      "image_url": "https://b.dam-img.rfdcontent.com/cms/012/216/583/600x600_smart_fit.jpg",
      "label": null,
      "last_post_at": "2026-12-28T08:00:05+00:00",
      "original_price": null,
      "pinned": true,
      "posted_at": "2026-12-28T08:00:05+00:00",
      "price": null,
      "replies": 0,
      "sale_info": "See Offers!",
      "savings": null,
      "score": 0,
      "title": "Shopping season's grand finale is here.",
      "topic_id": 2838247,
      "url": "https://forums.redflagdeals.com/best-buy-shopping-seasons-grand-finale-here-2838247/",
      "views": 434,
      "votes_down": null,
      "votes_up": null
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of topics returned in the current response page. |
| `forum` | The string identifier of the forum category being retrieved, such as 'hot_deals'. |
| `next_page` | The 1-based index of the following page, or null if there are no further results. |
| `topics[].topic_id` | The unique numerical identifier for the discussion thread. |
| `topics[].title` | The text title of the forum thread. |
| `topics[].dealer` | The name of the retailer or merchant associated with the deal. |
| `topics[].price` | The posted deal price as a formatted currency string, or null if not set. |
| `topics[].deal_url` | The outbound direct link to the merchant's promotion or product page. |
| `topics[].pinned` | Boolean indicating whether the topic is pinned or sponsored at the top of the forum. |
| `topics[].views` | The total number of views the forum thread has received. |

### Notes

- The 'per_page' parameter restricts page sizes to between 6 and 40 items.
- Pagination is 1-based via the 'page' parameter, and the next available page is provided in 'next_page'.
- Use the 'topic_id' field with [redflagdeals/get-deal](get-deal.md) to fetch original post text and reader comments.
- Use [redflagdeals/search-deals](search-deals.md) when looking for specific keywords instead of browsing chronologically.
- Data comes from RedFlagDeals and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/redflagdeals/hot-deals.json`](../../../catalog/models/redflagdeals/hot-deals.json) · Store page: https://www.sandbase.ai/model/redflagdeals/hot-deals
