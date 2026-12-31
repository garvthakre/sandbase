# hotukdeals Deal Listings API: pricing, parameters and code examples

`hotukdeals/list-deals` · data API · hotukdeals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hotukdeals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hotukdeals%2Flist-deals#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here for current UK deals or deals in a category.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hotukdeals%2Flist-deals#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hotukdeals%2Flist-deals#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hotukdeals/list-deals"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hotukdeals/list-deals', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hotukdeals/list-deals", {});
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
	result, err := c.Run(ctx, "hotukdeals/list-deals", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hotukdeals/list-deals` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page of 30 threads.  |
| `sort` | string |  | trending: rising now; new: newest; hottest: highest temperature recently.  |
| `group` | string |  | Group slug from /tag/<slug>, e.g. electronics, gaming, groceries; not combined with sort. Pattern: ^[a-z0-9][a-z0-9.-]*$.  |

## Details

This API retrieves a paginated list of 30 deal threads from hotukdeals, filtered by sorting preference or category group. It accepts optional parameters to specify the sort order, category slug, and page number. Each item contains thread details including title, price, merchant, voting temperature, and expiration status.

### Use cases

- Monitor trending or newly posted UK discounts across various online and local merchants.
- Track price drops and promotions within specific categories such as gaming or groceries.
- Discover deal IDs to fetch full thread details and discussion via [hotukdeals/get-deal](get-deal.md).
- Extract merchant IDs from current deals to locate related offers using [hotukdeals/search-deals](search-deals.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hotukdeals/list-deals" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `group` | string | No | Group slug from /tag/<slug>, e.g. electronics, gaming, groceries; not combined with sort. Pattern: ^[a-z0-9][a-z0-9.-]*$. |
| `page` | number | No | 1-based page of 30 threads. |
| `sort` | string | No | trending: rising now; new: newest; hottest: highest temperature recently. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 30,
  "deals": [
    {
      "author": "ZTS2023",
      "comment_count": 1,
      "deal_id": "5076121",
      "discount_percent": null,
      "ends_at": null,
      "group": {
        "name": "Fashion & Accessories",
        "slug": "fashion"
      },
      "image_url": "https://images.hotukdeals.com/threads/raw/AGUDF/5076121_1/re/300x300/qt/60/5076121_1.avif",
      "is_expired": false,
      "is_hot": true,
      "is_local": false,
      "link_host": "www.amazon.co.uk",
      "merchant": {
        "id": "1650",
        "name": "Amazon",
        "slug": "amazon-uk"
      },
      "next_best_price": null,
      "posted_at": "2026-12-28T13:47:35Z",
      "price": 173.42,
      "share_url": "https://www.hotukdeals.com/share-deal/5076121",
      "shipping_free": true,
      "shipping_price": null,
      "starts_at": null,
      "temperature": 101.45,
      "temperature_level": "Hot2",
      "title": "Citizen Men’s Automatic Tsuyosa Watch, Sapphire Crystal, Yellow Dial, Model: NJ0150-56Z",
      "type": "deal",
      "updated_at": "2026-12-28T13:48:37Z",
      "url": "https://www.hotukdeals.com/deals/citizen-mens-automatic-tsuyosa-watch-sapphire-crystal-yellow-dial-model-nj0150-56z-5076121",
      "voucher_code": null
    }
  ],
  "group": null,
  "last_page": 334,
  "listing": "trending",
  "merchant_id": null,
  "next_page": 2,
  "observed_at_ms": 1798476058046,
  "page": 1,
  "query": null,
  "total_count": 10000
}
```

### Response fields

| Field | Meaning |
|---|---|
| `deals[].deal_id` | Unique string identifier for the hotukdeals thread. |
| `deals[].title` | Full title of the posted deal. |
| `deals[].price` | Current listed deal price in British pounds. |
| `deals[].temperature` | Community voting score representing how hot or cold the deal is. |
| `deals[].is_expired` | Boolean flag indicating whether the deal is marked as expired. |
| `deals[].is_local` | Boolean flag indicating if the deal is limited to an in-store or local purchase. |
| `deals[].merchant.id` | Unique string identifier of the merchant selling the item. |
| `deals[].group.slug` | URL-friendly category slug associated with the deal, such as fashion or groceries. |
| `deals[].posted_at` | ISO 8601 timestamp indicating when the deal thread was published. |
| `next_page` | Integer indicating the next available 1-based page number, or null if on the last page. |

### Notes

- Pagination uses 1-based page indexing via the page parameter, with each page returning up to 30 threads.
- The group parameter filters by tag slug (such as electronics or groceries) and cannot be combined with the sort parameter.
- Pass deals[].deal_id to [hotukdeals/get-deal](get-deal.md) to access full thread content, description, and comments.
- Data comes from hotukdeals and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hotukdeals/list-deals.json`](../../../catalog/models/hotukdeals/list-deals.json) · Store page: https://www.sandbase.ai/model/hotukdeals/list-deals
