# HiBid Search Auctions API: pricing, parameters and code examples

`hibid/search-auctions` · data API · HiBid · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hibid.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hibid%2Fsearch-auctions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search active and archived HiBid auctions by keyword, location, auctioneer, or date. Returns event dates, locations, lot counts, and company details.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hibid%2Fsearch-auctions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hibid%2Fsearch-auctions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hibid/search-auctions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hibid/search-auctions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hibid/search-auctions", {});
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
	result, err := c.Run(ctx, "hibid/search-auctions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hibid/search-auctions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | Pattern: ^[A-Za-z0-9 -]{3,10}$.  |
| `page` | number |  | Page.  |
| `miles` | number |  | Radius around zip in miles (default 50 when zip is given). Requires zip.  |
| `query` | string |  | Keyword over auction titles and lots; with archived=true a date range is required.  |
| `state` | string |  | Two-letter US state or Canadian province code. Pattern: ^[A-Za-z]{2}$.  |
| `status` | string |  | OPEN: auctions accepting bids now (default). ALL: open and upcoming current auctions. Ignored when archived=true.  |
| `country` | string |  | Country.  |
| `archived` | boolean |  | Completed auctions from HiBid's archive instead of current ones.  |
| `date_end` | string |  | Archive only: latest closing date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `page_size` | number |  | Page size.  |
| `date_start` | string |  | Archive only: earliest closing date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `category_id` | string |  | Pattern: ^[0-9]{1,12}$.  |
| `auctioneer_id` | string |  | Only this auction company's auctions (HiBid company id, from `auctioneers`). Pattern: ^[0-9]{1,12}$.  |
| `shipping_offered` | boolean |  | Shipping offered.  |

## Details

This endpoint searches HiBid auctions across active sales and completed historical archives. It returns paginated auction summaries including identifiers, event dates, locations, lot counts, and auctioneer details based on criteria like keywords, location radius, company ID, or date ranges.

### Use cases

- Find auction IDs to query specific catalog listings using [hibid/search-lots](search-lots.md).
- List all active or upcoming auctions hosted by a specific auctioneer ID.
- Search for auctions within a defined mile radius of a target postal code.
- Retrieve historical completed auctions over a specific date range by setting archived to true.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hibid/search-auctions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `archived` | boolean | No | Completed auctions from HiBid's archive instead of current ones. |
| `auctioneer_id` | string | No | Only this auction company's auctions (HiBid company id, from `auctioneers`). Pattern: ^[0-9]{1,12}$. |
| `category_id` | string | No | Pattern: ^[0-9]{1,12}$. |
| `country` | string | No | Country. |
| `date_end` | string | No | Archive only: latest closing date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `date_start` | string | No | Archive only: earliest closing date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `miles` | number | No | Radius around zip in miles (default 50 when zip is given). Requires zip. |
| `page` | number | No | Page. |
| `page_size` | number | No | Page size. |
| `query` | string | No | Keyword over auction titles and lots; with archived=true a date range is required. |
| `shipping_offered` | boolean | No | Shipping offered. |
| `state` | string | No | Two-letter US state or Canadian province code. Pattern: ^[A-Za-z]{2}$. |
| `status` | string | No | OPEN: auctions accepting bids now (default). ALL: open and upcoming current auctions. Ignored when archived=true. |
| `zip` | string | No | Pattern: ^[A-Za-z0-9 -]{3,10}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "auctions": [
    {
      "address": "1560 Livingston Avenue Suite 104",
      "auctioneer": {
        "id": "149605",
        "name": "Treasure Vault, Inc."
      },
      "bid_close_at": "2026-12-28T08:35:00",
      "bid_open_at": "2026-12-27T16:35:00",
      "bid_type": "INTERNET_ONLY",
      "city": "INDIANAPOLIS",
      "currency": "USD",
      "description": "Treasure Hunt for Gold, Collectible Coins and Authentic Meteorites..!   There are only 59 lots in this auction....!!!  Massive value hiding in the lots:  Low...",
      "event_date_begin": "2026-12-27T00:00:00",
      "event_date_end": "2026-12-28T00:00:00",
      "event_date_info": null,
      "id": "805737",
      "image_url": "https://cdn.hibid.com/img.axd?id=8488743448&wid=&rwl=false&p=&ext=&w=0&h=0&t=&lp=&c=true&wt=false&sz=MAX&checksum=zRm1fu0eQKrUrjOTdibFKLC9xZW5sgcA",
      "lot_count": 59,
      "matching_lot_count": 0,
      "name": "12/28 MYSTERY LOT TREASURE HUNT  COINS METEORITES GOLD***A3",
      "open_lot_count": 26,
      "options": {
        "bidding": true,
        "catalog": true,
        "live_catalog": true,
        "preview": false,
        "registration": true,
        "shipping_type": "SHIPPING_OFFERED_ALL",
        "webcast": false
      },
      "source_type": "AF_360",
      "state": "IN",
      "status": "OPEN_LIVE_CATALOG",
      "url": "https://hibid.com/catalog/805737",
      "zip": "46218"
    }
  ],
  "count": 20,
  "filters": {
    "archived": false,
    "auctioneer_id": null,
    "category_id": null,
    "country": null,
    "date_end": null,
    "date_start": null,
    "miles": null,
    "query": null,
    "shipping_offered": false,
    "state": null,
    "status": "OPEN",
    "zip": null
  },
  "has_next": true,
  "next_page": 2,
  "observed_at_ms": 1798473981709,
  "page": 1,
  "page_size": 20,
  "total_count": 2544
}
```

### Response fields

| Field | Meaning |
|---|---|
| `auctions[].id` | Unique string identifier for the auction sale. |
| `auctions[].name` | Title or headline name of the auction event. |
| `auctions[].auctioneer.id` | Unique identifier for the auction company hosting the sale. |
| `auctions[].auctioneer.name` | Business name of the auctioneer. |
| `auctions[].bid_type` | Format of bidding accepted, such as INTERNET_ONLY or SIMULCAST. |
| `auctions[].bid_close_at` | Closing timestamp for bids formatted as an ISO 8601 string. |
| `auctions[].lot_count` | Total number of inventory lots listed in the auction. |
| `auctions[].open_lot_count` | Number of lots in the auction currently open for bidding. |
| `auctions[].options.shipping_type` | Shipping availability setting for the auction, such as SHIPPING_OFFERED_ALL. |
| `total_count` | Total number of auctions matching the search criteria across all pages. |

### Notes

- When searching past sales with `archived` set to true, both `date_start` and `date_end` are required in YYYY-MM-DD format, and `status` is ignored.
- Radius searches via `miles` require the `zip` parameter and default to 50 miles if not specified.
- Use the returned `auctions[].id` with [hibid/auction](auction.md) to fetch complete auction metadata or [hibid/search-lots](search-lots.md) to inspect individual catalog items.
- Pagination is controlled using `page` and `page_size`, with `has_next` and `next_page` indicating further results.
- Data comes from HiBid and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hibid/search-auctions.json`](../../../catalog/models/hibid/search-auctions.json) · Store page: https://www.sandbase.ai/model/hibid/search-auctions
