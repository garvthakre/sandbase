# mydealz Current Deals API: pricing, parameters and code examples

`mydealz-de/list-deals` · data API · mydealz · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mydealz.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mydealz-de%2Flist-deals#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here for current German deals or deals in a category.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mydealz-de%2Flist-deals#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mydealz-de%2Flist-deals#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mydealz-de/list-deals"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mydealz-de/list-deals', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mydealz-de/list-deals", {});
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
	result, err := c.Run(ctx, "mydealz-de/list-deals", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mydealz-de/list-deals` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page of 30 threads.  |
| `sort` | string |  | trending: rising now (/trending); new: newest (/alles); hottest: highest temperature recently (/heisseste).  |
| `group` | string |  | Group slug from /gruppe/<slug>, e.g. elektronik, gaming, lebensmittel; not combined with sort. Pattern: ^[a-z0-9][a-z0-9.-]*$.  |

## Details

This API retrieves a paginated list of 30 deals from mydealz.de based on sorting preferences or category groups. It accepts parameters for sort order (trending, new, or hottest), category group slugs, and page numbers.

### Use cases

- Monitor trending consumer discounts across Germany in real time.
- Track newly posted deals in specific product categories like electronics or groceries.
- Collect high-engagement deals sorted by community temperature scores.
- Extract deal and merchant identifiers to fetch extended details from related endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mydealz-de/list-deals" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `group` | string | No | Group slug from /gruppe/<slug>, e.g. elektronik, gaming, lebensmittel; not combined with sort. Pattern: ^[a-z0-9][a-z0-9.-]*$. |
| `page` | number | No | 1-based page of 30 threads. |
| `sort` | string | No | trending: rising now (/trending); new: newest (/alles); hottest: highest temperature recently (/heisseste). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 30,
  "deals": [
    {
      "author": "enuri",
      "comment_count": 1,
      "deal_id": "2903022",
      "discount_percent": null,
      "ends_at": null,
      "group": {
        "name": "Elektronik",
        "slug": "elektronik"
      },
      "image_url": "https://static.mydealz.de/threads/raw/ZHfvP/2903022_1/re/300x300/qt/60/2903022_1.jpg",
      "is_expired": false,
      "is_hot": true,
      "is_local": false,
      "link_host": "www.alibaba.com",
      "merchant": {
        "id": "4337",
        "name": "Alibaba",
        "slug": "german-alibaba-com"
      },
      "next_best_price": 56.12,
      "posted_at": "2026-12-28T14:23:45Z",
      "price": 38.8,
      "share_url": "https://www.mydealz.de/share-deal/2903022",
      "shipping_free": false,
      "shipping_price": null,
      "starts_at": null,
      "temperature": 101.49,
      "temperature_level": "Hot2",
      "title": "Keyestudio Smart Little Turtle Robot V3.0: STEM-Roboterbausatz für Arduino mit Bluetooth, Ultraschallsensor, App- & IR-Steuerung | Neukunden",
      "type": "deal",
      "updated_at": "2026-12-28T14:31:32Z",
      "url": "https://www.mydealz.de/deals/keyestudio-smart-little-turtle-robot-v30-arduino-stem-bausatz-mit-bluetooth-ultraschallsensor-app-ir-steuerung-ohne-loten-neukun...",
      "voucher_code": null
    }
  ],
  "group": null,
  "last_page": 334,
  "listing": "trending",
  "merchant_id": null,
  "next_page": 2,
  "observed_at_ms": 1798476038888,
  "page": 1,
  "query": null,
  "total_count": 10000
}
```

### Response fields

| Field | Meaning |
|---|---|
| `deals[].deal_id` | Unique string identifier for the deal thread. |
| `deals[].title` | Full title and promotional description of the deal. |
| `deals[].price` | Offer price in EUR. |
| `deals[].next_best_price` | Comparison reference price in EUR, or null if unavailable. |
| `deals[].temperature` | Community voting score representing deal popularity. |
| `deals[].merchant.id` | Unique numeric identifier for the merchant selling the item. |
| `deals[].group.slug` | URL-friendly category group identifier, such as elektronik. |
| `deals[].is_expired` | Boolean flag indicating whether the deal is no longer active. |
| `deals[].posted_at` | ISO 8601 timestamp indicating when the deal was submitted. |
| `next_page` | 1-based index of the following page of results, or null if on the last page. |

### Notes

- The `group` parameter cannot be combined with `sort`; it filters deals strictly by the category group slug.
- Pagination uses 1-based indexing via the `page` parameter, returning 30 threads per page up to `last_page`.
- Use `deals[].deal_id` with [mydealz-de/get-deal](get-deal.md) to fetch full thread details, or pass `deals[].merchant.id` to [mydealz-de/search-deals](search-deals.md) to filter deals by vendor.
- Data comes from mydealz and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mydealz-de/list-deals.json`](../../../catalog/models/mydealz-de/list-deals.json) · Store page: https://www.sandbase.ai/model/mydealz-de/list-deals
