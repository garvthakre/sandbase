# Goldin Auction Directory API: pricing, parameters and code examples

`goldin/list-auctions` · data API · Goldin · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/goldin.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=goldin%2Flist-auctions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find an auction_id or auction_slug, then search_lots(auction_id=...) for its lots.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=goldin%2Flist-auctions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=goldin%2Flist-auctions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "goldin/list-auctions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('goldin/list-auctions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("goldin/list-auctions", {});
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
	result, err := c.Run(ctx, "goldin/list-auctions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/goldin/list-auctions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page over the returned list. Default 1.  |
| `order` | string |  | Sort by end date. Default asc.  |
| `status` | string |  | The site's status filter. Default Active.  |
| `page_size` | number |  | Default 50.  |

## Details

Returns a list of Goldin auction events, including currently active sales, previews, and completed historical auctions. It accepts optional filter parameters for auction status, sort order by end date, and pagination controls. Each record includes event IDs, URL slugs, run dates, and buyer's premium rates.

### Use cases

- Find an auction ID or slug to look up constituent lots using goldin/search-lots.
- Track upcoming auction schedules and closing timestamps across weekly and specialty events.
- Retrieve buyer's premium rates and extended bidding durations for active auctions.
- Compile a historical catalog of completed Goldin auctions dating back to 2012.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/goldin/list-auctions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `order` | string | No | Sort by end date. Default asc. |
| `page` | number | No | 1-based page over the returned list. Default 1. |
| `page_size` | number | No | Default 50. |
| `status` | string | No | The site's status filter. Default Active. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "auctions": [
    {
      "auction_id": "202412-0417-0001-a8ba7d0b-56b7-4a95-8efc-c8b2c7850068",
      "auction_slug": "weekly-auction-dec-2-dec-11nymoa",
      "auction_type": "Weekly",
      "buyer_premium_percent": 22,
      "description_html": null,
      "end_timestamp": "2025-12-12T03:00:00Z",
      "extended_bidding_duration": 30,
      "extended_bidding_status": "Not_Started",
      "image_url": "https://d2tt46f3mh26nl.cloudfront.net/public/Auctions/202412-0417-0001-a8ba7d0b-56b7-4a95-8efc-c8b2c7850068/WeeklyAuctionDec2__a12e417a-528e-457f-aac3-f7fa2c...",
      "start_timestamp": "2025-12-02T22:00:00Z",
      "status": "Completed",
      "title": "Weekly Auction Dec 2 - Dec 11",
      "url": "https://goldin.co/auction/weekly-auction-dec-2-dec-11nymoa"
    }
  ],
  "count": 8,
  "next_page": null,
  "observed_at_ms": 1798474391208,
  "order": "asc",
  "page": 1,
  "page_size": 50,
  "status": "Active",
  "total": 8
}
```

### Response fields

| Field | Meaning |
|---|---|
| `auctions[].auction_id` | Unique identifier for the auction event, formatted as a date-prefixed UUID string. |
| `auctions[].auction_slug` | URL-safe string identifier for the auction used in website paths. |
| `auctions[].auction_type` | Format or schedule category of the auction, such as Weekly. |
| `auctions[].buyer_premium_percent` | Percentage added on top of the hammer price as the buyer's premium. |
| `auctions[].start_timestamp` | ISO 8601 UTC timestamp indicating when bidding opens. |
| `auctions[].end_timestamp` | ISO 8601 UTC timestamp indicating when scheduled bidding closes. |
| `auctions[].extended_bidding_duration` | Length of extended bidding intervals in minutes. |
| `auctions[].status` | Current auction lifecycle status, such as Active or Completed. |
| `total` | Total number of auctions matching the status filter across all pages. |
| `observed_at_ms` | Epoch timestamp in milliseconds when the response data was captured. |

### Notes

- Pagination uses 1-based numbering via `page` and `page_size`, returning `next_page` as `null` when no further records remain.
- Set `status` to `Active` (default, includes previews), `Completed`, or `All` to adjust which lifecycle states are returned.
- Use the returned `auction_id` with [goldin/search-lots](search-lots.md) to query individual items within an auction.
- Data comes from Goldin and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/goldin/list-auctions.json`](../../../catalog/models/goldin/list-auctions.json) · Store page: https://www.sandbase.ai/model/goldin/list-auctions
