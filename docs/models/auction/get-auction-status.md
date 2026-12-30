# Auction.com Get Auction Status API: pricing, parameters and code examples

`auction/get-auction-status` · data API · Auction.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/auction-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=auction%2Fget-auction-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Refreshing bid state for listings already known, or checking many listings cheaply.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=auction%2Fget-auction-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=auction%2Fget-auction-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "auction/get-auction-status", "listing_ids": ["2204557", "2202392"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('auction/get-auction-status', {'listing_ids': ['2204557', '2202392']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("auction/get-auction-status", {
  "listing_ids": [
    "2204557",
    "2202392"
  ]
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
	result, err := c.Run(ctx, "auction/get-auction-status", sandbase.Params{
		"listing_ids": []any{"2204557", "2202392"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/auction/get-auction-status` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `listing_ids` | array | yes | Listing ids.  |

## Details

This API retrieves current auction and listing statuses for up to 20 listings in a single batch request. It accepts an array of listing ID strings and returns active bidding details, reserve status, and scheduling metadata for each. Use this endpoint to periodically poll updates on known listings without requesting full property records.

### Use cases

- Refresh current highest bids and bid increments for a watchlist of tracked properties.
- Check whether an online auction has ended and if the reserve price was met.
- Monitor batch listing status transitions such as moving to coming soon or no sale.
- Verify winning bid amounts or outcome states after an auction segment closes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/auction/get-auction-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"listing_ids": ["2204557", "2202392"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `listing_ids` | array<string> | Yes | Listing ids. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 2,
  "country": "US",
  "currency": "USD",
  "listings": [
    {
      "listing_id": "2204557",
      "listing_status": "NO_SALE",
      "listing_status_label": "Coming Soon",
      "online_auction": {
        "current_highest_bid": {
          "amount": 197500,
          "bid_id": "9868849",
          "type": "SELLER",
          "updated_date": "2026-10-12T14:17:03.056574Z"
        },
        "current_increment_amount": 2500,
        "current_time": "2026-12-28T17:01:41.207985430Z",
        "initial_end_date": "2026-10-12T14:19:00Z",
        "online_segment_id": "1199014",
        "reserve_status": "RESERVE_NOT_MET",
        "segment_status": "ENDED",
        "segment_type": "ENGLISH",
        "start_date": "2026-10-10T12:00:00Z",
        "starting_bid_amount": 85000,
        "subject_to_status": "NONE",
        "update_date": "2026-10-12T14:19:05.156302Z",
        "winning_bid_amount": null
      },
      "starting_bid": 85000,
      "updated_date": "2026-10-12T14:19:06.215835Z"
    }
  ],
  "missing_listing_ids": [],
  "observed_at_ms": 1798477301647
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of listings returned in the response array. |
| `listings[].listing_id` | The unique identifier string for the property listing. |
| `listings[].listing_status` | The operational code representing the listing state, such as NO_SALE. |
| `listings[].starting_bid` | The initial minimum bid required for the listing, represented as an integer amount in the response currency. |
| `listings[].online_auction.segment_status` | The current state of the online auction segment, such as ENDED. |
| `listings[].online_auction.reserve_status` | The status indicating whether the seller's minimum reserve threshold has been met, such as RESERVE_NOT_MET. |
| `listings[].online_auction.current_highest_bid.amount` | The numerical amount of the latest leading bid, or null if no bids have been placed. |
| `listings[].online_auction.current_increment_amount` | The minimum monetary amount required above the current bid for the next valid bid. |
| `missing_listing_ids` | A list of requested listing IDs that could not be found or resolved. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the status snapshot was captured. |

### Notes

- Accepts a maximum of 20 listing IDs per request inside the `listing_ids` array.
- Any requested IDs that are invalid or not found are returned in the `missing_listing_ids` array.
- All monetary values are reported as integers in the specified `currency` (for example, USD).
- To retrieve comprehensive property attributes and location details beyond auction status, use [auction/get-listing](get-listing.md).
- Data comes from Auction.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/auction/get-auction-status.json`](../../../catalog/models/auction/get-auction-status.json) · Store page: https://www.sandbase.ai/model/auction/get-auction-status
