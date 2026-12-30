# PS Auction Search Items API: pricing, parameters and code examples

`psauction-se/search-items` · data API · PS Auction · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ps-auction.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=psauction-se%2Fsearch-items#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search auction lots and metadata from PS Auction using text queries, category IDs, location slugs, reserve status, and auction type filters.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=psauction-se%2Fsearch-items#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=psauction-se%2Fsearch-items#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "psauction-se/search-items"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('psauction-se/search-items', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("psauction-se/search-items", {});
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
	result, err := c.Run(ctx, "psauction-se/search-items", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/psauction-se/search-items` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `sort` | string |  | Sort key as the site names it; `real_endtime` is closing soonest.  |
| `limit` | number |  | Page size; 48 is the site default, 144 the largest the API accepts.  |
| `query` | string |  | Free text (`params[freeText]`), e.g. `svets`. Optional: without it the search lists every matching lot.  |
| `language` | string |  | Swedish (psauction.se) or English (psauction.com) texts; prices stay in SEK.  |
| `location` | string |  | Location slug from get_filters: `SE`, `SE_{county}` or `SE_{county}_{city}`, e.g. `SE_Skåne_Malmö`. Pattern: ^SE(_[^_&=?#/]{1,60}){0,2}$.  |
| `shipping` | string |  | Shipping.  |
| `sort_dir` | string |  | Sort dir.  |
| `hide_ended` | boolean |  | Exclude closed lots (default true, as the site does).  |
| `auction_type` | string |  | Avyttring, Konkurs, Avveckling or Outlet.  |
| `item_type_ids` | array |  | Item type (category) ids from get_filters, e.g. [88] for Verktyg; several ids are OR-ed.  |
| `only_no_reserve` | boolean |  | Only lots without a reserve price.  |

## Details

Returns paginated search results and summary metadata for auction lots on PS Auction. It accepts optional free-text queries alongside filters such as category IDs, location slugs, auction type, and reserve status. By default, it retrieves open lots sorted according to the specified parameters.

### Use cases

- Search for specific equipment, such as welding machines or tractors, using free-text keywords.
- Filter active lots by geographic region using standardized Swedish location slugs.
- List all lots within a specific category ID, such as tools (Verktyg), sorted by closing time or bid value.
- Identify lots selling without a reserve price across various liquidation or bankruptcy auctions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/psauction-se/search-items" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `auction_type` | string | No | Avyttring, Konkurs, Avveckling or Outlet. |
| `hide_ended` | boolean | No | Exclude closed lots (default true, as the site does). |
| `item_type_ids` | array<number> | No | Item type (category) ids from get_filters, e.g. [88] for Verktyg; several ids are OR-ed. |
| `language` | string | No | Swedish (psauction.se) or English (psauction.com) texts; prices stay in SEK. |
| `limit` | number | No | Page size; 48 is the site default, 144 the largest the API accepts. |
| `location` | string | No | Location slug from get_filters: `SE`, `SE_{county}` or `SE_{county}_{city}`, e.g. `SE_Skåne_Malmö`. Pattern: ^SE(_[^_&=?#/]{1,60}){0,2}$. |
| `only_no_reserve` | boolean | No | Only lots without a reserve price. |
| `page` | number | No | Page. |
| `query` | string | No | Free text (`params[freeText]`), e.g. `svets`. Optional: without it the search lists every matching lot. |
| `shipping` | string | No | Shipping. |
| `sort` | string | No | Sort key as the site names it; `real_endtime` is closing soonest. |
| `sort_dir` | string | No | Sort dir. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 48,
  "filters": {
    "auction_type": null,
    "hide_ended": true,
    "item_type_ids": [],
    "location": null,
    "only_no_reserve": false,
    "shipping": null,
    "sort": null,
    "sort_dir": null
  },
  "items": [
    {
      "active": true,
      "bid_count": 92,
      "cancellation_message": null,
      "cancelled": false,
      "currency": "SEK",
      "ends_at": "2026-12-29T09:00:00+00:00",
      "has_video": false,
      "id": 2063849,
      "image_url": "https://d2q01ftr6ua4w.cloudfront.net/assets/images/thumb_10863186_item_image_fixed_480x340.png?t=1797576593",
      "item_number": "1631221",
      "leading_bid": 19500,
      "location": "Svenljunga",
      "no_reserve": false,
      "reserve_price_reached": false,
      "slug": "klader-skor-och-butiksinredning-ca-75-pallar-burar",
      "title": "Kläder, skor och butiksinredning - ca 75 pallar/burar",
      "updated_at": "2026-12-18T07:06:19+00:00",
      "url": "https://psauction.se/item/view/1631221/klader-skor-och-butiksinredning-ca-75-pallar-burar"
    }
  ],
  "language": "sv",
  "next_page": 2,
  "observed_at_ms": 1798474311339,
  "page": 1,
  "page_size": 48,
  "query": null,
  "total": 3057,
  "total_pages": 64
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of items returned in the current page response. |
| `total` | The total number of auction lots matching the applied search criteria across all pages. |
| `items[].id` | The internal numeric identifier for the auction lot. |
| `items[].title` | The headline title describing the auction lot. |
| `items[].leading_bid` | The current highest bid placed on the lot, expressed as an integer in the currency specified by items[].currency (SEK). |
| `items[].bid_count` | The total number of bids submitted for the lot so far. |
| `items[].ends_at` | The closing date and time of the auction lot formatted as an ISO 8601 timestamp with UTC offset. |
| `items[].no_reserve` | Boolean indicating whether the lot is being auctioned without a minimum reserve price. |
| `items[].url` | The direct web address to view the lot listing on the PS Auction website. |
| `next_page` | The page index to supply in subsequent requests to fetch the next batch of items, or null if on the last page. |

### Notes

- Category values for `item_type_ids` and region values for `location` can be discovered using [psauction-se/get-filters](get-filters.md).
- Pagination is controlled using `page` and `limit`, with `limit` defaulting to 48 and accepting a maximum value of 144 items per request.
- Closed lots are excluded automatically unless `hide_ended` is explicitly set to `false`.
- Full item descriptions, bidding histories, and additional imagery can be fetched per lot using [psauction-se/get-item](get-item.md).
- Data comes from PS Auction and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/psauction-se/search-items.json`](../../../catalog/models/psauction-se/search-items.json) · Store page: https://www.sandbase.ai/model/psauction-se/search-items
