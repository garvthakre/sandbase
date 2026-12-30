# PS Auction List Auction Items API: pricing, parameters and code examples

`psauction-se/list-auction-items` · data API · PS Auction · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ps-auction.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=psauction-se%2Flist-auction-items#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Walking a whole auction from list_auctions, or reading an auction's closed results.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=psauction-se%2Flist-auction-items#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=psauction-se%2Flist-auction-items#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "psauction-se/list-auction-items", "auction_number": 71727}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('psauction-se/list-auction-items', {'auction_number': 71727})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("psauction-se/list-auction-items", {
  "auction_number": 71727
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
	result, err := c.Run(ctx, "psauction-se/list-auction-items", sandbase.Params{
		"auction_number": 71727,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/psauction-se/list-auction-items` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A psauction.se auction URL, `https://psauction.se/auction/{number}/{slug}` or `/auction/ended/{number}/{slug}` (which implies ended).  |
| `page` | number |  | Page.  |
| `sort` | string |  | Sort.  |
| `ended` | boolean |  | Read the closed results (`/items/ended`) instead of the open lots.  |
| `limit` | number |  | Limit.  |
| `language` | string |  | Language.  |
| `sort_dir` | string |  | Sort dir.  |
| `auction_number` | number |  | Public auction number (`number`), e.g. 69824; not the internal auction id. Exactly one of auction_number or url.  |

## Details

Returns the lot listings for a specific PS Auction sale alongside top-level auction details. It requires either a public auction number or a valid auction URL, with optional filters for pagination, sorting, language, and closed results. For comprehensive item specifications or bidder history for a single lot, use the item endpoint.

### Use cases

- Paginating through all active lots within a specific bankruptcy or surplus auction.
- Retrieving final winning bid amounts and bid counts for an auction that recently closed.
- Displaying high-level auction metadata such as location, scheduled end time, and item counts.
- Monitoring auction catalog updates after discovering an auction via the auctions list.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/psauction-se/list-auction-items" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"auction_number": 71727}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `auction_number` | number | No | Public auction number (`number`), e.g. 69824; not the internal auction id. Exactly one of auction_number or url. |
| `ended` | boolean | No | Read the closed results (`/items/ended`) instead of the open lots. |
| `language` | string | No | Language. |
| `limit` | number | No | Limit. |
| `page` | number | No | Page. |
| `sort` | string | No | Sort. |
| `sort_dir` | string | No | Sort dir. |
| `url` | string | No | A psauction.se auction URL, `https://psauction.se/auction/{number}/{slug}` or `/auction/ended/{number}/{slug}` (which implies ended). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "auction": {
    "auction_number": 71727,
    "category": "",
    "closing_day": "2026-12-29",
    "description_html": "<p><u>Inga reservationspriser.</u></p>\n\n<p>Auktionen inneh&aring;ller bland annat stork&ouml;ks- och restaurangutrustning fr&aring;n Profma AB:s konkursbo. H...",
    "ends_at": "2026-12-29T15:19:00+00:00",
    "free_shipping": null,
    "id": 71777,
    "image_url": "https://d2q01ftr6ua4w.cloudfront.net/assets/images/thumb_10868215_auction_image_banner.png?t=1797852018",
    "is_bankruptcy": false,
    "is_ended": false,
    "location": "51250 Svenljunga",
    "no_reserve": false,
    "object_count": 51,
    "slug": "profma-ab-i-konkurs-17",
    "title": "Profma AB i konkurs",
    "url": "https://psauction.se/auction/71727/profma-ab-i-konkurs-17"
  },
  "count": 50,
  "ended": false,
  "items": [
    {
      "active": true,
      "bid_count": 8,
      "cancellation_message": null,
      "cancelled": false,
      "currency": "SEK",
      "ends_at": "2026-12-29T14:29:00+00:00",
      "has_video": false,
      "id": 2063547,
      "image_url": "https://d2q01ftr6ua4w.cloudfront.net/assets/images/thumb_10854958_item_image_fixed_480x340.jpg?t=1797409606",
      "item_number": "1630919",
      "leading_bid": 700,
      "location": "Svenljunga",
      "no_reserve": true,
      "reserve_price_reached": true,
      "slug": "dubbelugn-eloma",
      "title": "Dubbelugn Eloma",
      "updated_at": "2026-12-21T14:44:51+00:00",
      "url": "https://psauction.se/item/view/1630919/dubbelugn-eloma"
    }
  ],
  "language": "sv",
  "next_page": 2,
  "observed_at_ms": 1798477409712,
  "page": 1,
  "page_size": 50,
  "total": 51,
  "total_pages": 2
}
```

### Response fields

| Field | Meaning |
|---|---|
| `auction.auction_number` | The public identifier number for the auction, distinct from the internal database ID. |
| `auction.ends_at` | The scheduled final closing date and time for the overall auction as an ISO 8601 timestamp. |
| `auction.object_count` | Total count of lots included within this auction. |
| `items[].item_number` | The public lot number as a string, matching the identifier used on psauction.se URLs. |
| `items[].leading_bid` | Current highest bid amount or final winning bid, expressed as a numeric value in the specified currency. |
| `items[].bid_count` | The number of bids placed so far on the individual lot. |
| `items[].reserve_price_reached` | Boolean flag indicating whether the auction lot's reserve price threshold has been met. |
| `items[].ends_at` | Closing time for the specific item lot as an ISO 8601 timestamp with UTC offset. |
| `next_page` | The page number for the next batch of results, or null if on the final page. |
| `total` | The total number of lot items matching the query within the auction. |

### Notes

- You must pass exactly one identifier: either `auction_number` (such as `71727`) or `url` (e.g., `https://psauction.se/auction/{number}/{slug}`).
- Setting `ended` to `true` queries closed items; results remain accessible for approximately one week after sale conclusion, after which the ended query returns an empty items array with `total: 0`.
- Pagination is handled via `page` and `limit`, with responses including `next_page` and `total_pages` to navigate through catalogs exceeding the per-page limit.
- Discover auction numbers using [psauction-se/list-auctions](list-auctions.md), or inspect individual lots in detail with [psauction-se/get-item](get-item.md).
- Data comes from PS Auction and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/psauction-se/list-auction-items.json`](../../../catalog/models/psauction-se/list-auction-items.json) · Store page: https://www.sandbase.ai/model/psauction-se/list-auction-items
