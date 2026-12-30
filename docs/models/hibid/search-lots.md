# HiBid Search Lots API: pricing, parameters and code examples

`hibid/search-lots` · data API · HiBid · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hibid.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hibid%2Fsearch-lots#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find lot ids (for `lot` and `lot_bids`) and auction ids, or to list one auction's catalog (auction_id, sort LOT_NUMBER).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hibid%2Fsearch-lots#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hibid%2Fsearch-lots#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hibid/search-lots"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hibid/search-lots', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hibid/search-lots", {});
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
	result, err := c.Run(ctx, "hibid/search-lots", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hibid/search-lots` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | Postal code for a radius search; combine with miles (default 50). Pattern: ^[A-Za-z0-9 -]{3,10}$.  |
| `page` | number |  | 1-based page; `next_page` of the previous result.  |
| `sort` | string |  | NO_ORDER is HiBid's default relevance order; LOT_NUMBER for catalog order within an auction; TIME_LEFT for lots closing soonest.  |
| `miles` | number |  | Radius around zip in miles. Requires zip.  |
| `query` | string |  | Keyword search over lot titles and descriptions.  |
| `state` | string |  | Two-letter US state or Canadian province code of the auction location, e.g. FL, ON. Pattern: ^[A-Za-z]{2}$.  |
| `status` | string |  | OPEN: lots accepting bids now (default). ALL: open, upcoming and closed lots of current auctions. TOP: HiBid's featured 'top lots' ranking.  |
| `country` | string |  | Country name as HiBid spells it.  |
| `archived` | boolean |  | Search HiBid's archive of completed auctions (results carry price_realized). Requires auction_id: the archive is only served per auction.  |
| `page_size` | number |  | Page size.  |
| `auction_id` | string |  | Restrict to one auction (HiBid eventId, from `search_auctions` or a /catalog/{id} URL). Pattern: ^[0-9]{1,12}$.  |
| `category_id` | string |  | HiBid category id, e.g. 700001 (Antiques & Collectibles) or 40125 (Coins - US - Dollars); `lot` returns a lot's category path with ids. Pattern: ^[0-9]{1,12}$.  |
| `shipping_offered` | boolean |  | Only lots the auctioneer ships.  |

## Details

The HiBid Search Lots API queries individual auction lots across active and past events using text keywords, locations, categories, or specific auction identifiers. It returns paginated lists of lots along with image links, current bidding statistics, hammer prices, and parent auction metadata. All filters are optional, though retrieving archived sale results requires specifying an auction ID.

### Use cases

- Find specific lot IDs to fetch detailed item data using the lot API.
- Export the complete inventory catalog of a single auction in lot order.
- Retrieve historical hammer prices and final bids for a completed archive auction.
- Monitor live bidding activity and closing times for lots within a specific geographic radius.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hibid/search-lots" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `archived` | boolean | No | Search HiBid's archive of completed auctions (results carry price_realized). Requires auction_id: the archive is only served per auction. |
| `auction_id` | string | No | Restrict to one auction (HiBid eventId, from `search_auctions` or a /catalog/{id} URL). Pattern: ^[0-9]{1,12}$. |
| `category_id` | string | No | HiBid category id, e.g. 700001 (Antiques & Collectibles) or 40125 (Coins - US - Dollars); `lot` returns a lot's category path with ids. Pattern: ^[0-9]{1,12}$. |
| `country` | string | No | Country name as HiBid spells it. |
| `miles` | number | No | Radius around zip in miles. Requires zip. |
| `page` | number | No | 1-based page; `next_page` of the previous result. |
| `page_size` | number | No | Page size. |
| `query` | string | No | Keyword search over lot titles and descriptions. |
| `shipping_offered` | boolean | No | Only lots the auctioneer ships. |
| `sort` | string | No | NO_ORDER is HiBid's default relevance order; LOT_NUMBER for catalog order within an auction; TIME_LEFT for lots closing soonest. |
| `state` | string | No | Two-letter US state or Canadian province code of the auction location, e.g. FL, ON. Pattern: ^[A-Za-z]{2}$. |
| `status` | string | No | OPEN: lots accepting bids now (default). ALL: open, upcoming and closed lots of current auctions. TOP: HiBid's featured 'top lots' ranking. |
| `zip` | string | No | Postal code for a radius search; combine with miles (default 50). Pattern: ^[A-Za-z0-9 -]{3,10}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "filters": {
    "archived": false,
    "auction_id": null,
    "category_id": null,
    "country": null,
    "miles": null,
    "query": null,
    "shipping_offered": false,
    "sort": "NO_ORDER",
    "state": null,
    "status": "OPEN",
    "zip": null
  },
  "has_next": true,
  "lots": [
    {
      "auction": {
        "auctioneer": {
          "id": "150332",
          "name": "SnapBack Collectibles"
        },
        "bid_close_at": "2026-12-28T11:00:00",
        "bid_open_at": "2026-12-26T21:54:00",
        "bid_type": "INTERNET_ONLY",
        "city": "Camp Hill",
        "currency": "USD",
        "id": "805623",
        "name": "Monday Collectibles Auction - December 28th",
        "state": "PA",
        "status": "OPEN_LIVE_CATALOG",
        "zip": "17011"
      },
      "description": "This sports card features Dan Marino and Mark Duper from the Panini Phoenix Treasured Tandems set, card number TT-MIA. The card depicts the Miami Dolphins le...",
      "estimate": null,
      "id": "337625395",
      "image_full_url": "https://cdn.hibid.com/img.axd?id=8488579482&wid=&rwl=false&p=&ext=&w=0&h=0&t=&lp=&c=true&wt=false&sz=MAX&checksum=6EywNgVYs%2b%2fB0pa1UPMYEBUevd2x6tdU",
      "image_url": "https://cdn.hibid.com/img.axd?id=8488579482&wid=&rwl=false&p=&ext=&w=0&h=0&t=&lp=&c=true&wt=false&sz=MAX&checksum=6EywNgVYs%2b%2fB0pa1UPMYEBUevd2x6tdU&h=350&...",
      "item_id": 54971351,
      "lead": "Dan Marino Mark Duper Treasured Tandems Card",
      "lot_number": "22",
      "picture_count": 2,
      "quantity": 1,
      "sale_order": 22,
      "shipping_offered": true,
      "state": {
        "bid_count": 0,
        "buy_now": 0,
        "high_bid": 0,
        "is_archived": false,
        "is_closed": true,
        "is_live": false,
        "min_bid": 0,
        "price_realized": 0,
        "price_realized_message": null,
        "reserve_satisfied": true,
        "show_reserve_status": false,
        "status": "CLOSED",
        "time_left_seconds": -52.239999999999995
      },
      "url": "https://hibid.com/lot/337625395"
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798473982344,
  "page": 1,
  "page_size": 25,
  "total_count": 10000
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of lots returned in the current response page. |
| `has_next` | A boolean indicating whether additional result pages exist. |
| `lots[].id` | The unique identifier for the lot, used as an input parameter for item-level lookups. |
| `lots[].lead` | The headline title or primary description of the auction lot. |
| `lots[].auction.id` | The unique identifier of the auction hosting the lot. |
| `lots[].auction.bid_close_at` | The scheduled bidding closing timestamp for the auction in ISO 8601 format. |
| `lots[].shipping_offered` | A boolean indicating whether the auctioneer provides shipping for the item. |
| `lots[].state.price_realized` | The final winning bid or hammer price in the auction currency, or zero if unsold or active. |
| `lots[].state.status` | The current lot status, such as OPEN or CLOSED. |
| `total_count` | The total number of lots matching the search criteria across all pages. |

### Notes

- Setting `archived` to true requires a valid `auction_id` to retrieve historical lots and realized prices.
- Pagination is handled via 1-based indexing using `page` and `page_size`, which defaults to 25 and accepts up to 100 items per request.
- Use the returned `lots[].id` values to query deeper bidding history through [hibid/lot-bids](lot-bids.md) or full item details via [hibid/lot](lot.md).
- Data comes from HiBid and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hibid/search-lots.json`](../../../catalog/models/hibid/search-lots.json) · Store page: https://www.sandbase.ai/model/hibid/search-lots
