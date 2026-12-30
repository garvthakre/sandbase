# Sotheby's Auction Lots API: pricing, parameters and code examples

`sothebys/auction-lots` · data API · Sotheby's · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sotheby-s.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sothebys%2Fauction-lots#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use with an auction_id from auction or from a search Auction hit to list what is or was offered and what it fetched.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sothebys%2Fauction-lots#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sothebys%2Fauction-lots#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sothebys/auction-lots", "auction_id": "68744939-7fe5-4007-8eaf-e0e16c505130"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sothebys/auction-lots', {'auction_id': '68744939-7fe5-4007-8eaf-e0e16c505130'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sothebys/auction-lots", {
  "auction_id": "68744939-7fe5-4007-8eaf-e0e16c505130"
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
	result, err := c.Run(ctx, "sothebys/auction-lots", sandbase.Params{
		"auction_id": "68744939-7fe5-4007-8eaf-e0e16c505130",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sothebys/auction-lots` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Lots per page (the site uses 48).  |
| `offset` | number |  | Zero-based position of the first lot; pass next_offset from the previous call.  |
| `auction_id` | string | yes | Pattern: ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$.  |

## Details

This endpoint returns the catalogue lot cards for a specified Sotheby's auction in sequence order, including estimated values, bidding states, withdrawal status, and lot images. It requires an auction UUID alongside standard offset-based pagination parameters.

### Use cases

- Enumerate all lots belonging to an auction retrieved from [sothebys/auction](auction.md).
- Extract initial price estimates, currencies, and starting bids across an entire auction catalogue.
- Check real-time or concluded bidding statuses, including reserve state and final hammer prices.
- Collect lot identifiers to look up full catalogue essays and provenance details using [sothebys/lot](lot.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sothebys/auction-lots" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"auction_id": "68744939-7fe5-4007-8eaf-e0e16c505130", "limit": 48, "offset": 0}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `auction_id` | string | Yes | Pattern: ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$. |
| `limit` | number | No | Lots per page (the site uses 48). |
| `offset` | number | No | Zero-based position of the first lot; pass next_offset from the previous call. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "auction_id": "68744939-7fe5-4007-8eaf-e0e16c505130",
  "count": 48,
  "has_next_page": true,
  "limit": 48,
  "lots": [
    {
      "bid_state": {
        "bid_method": "Absentee",
        "bid_phase": "Closed",
        "closing_time": null,
        "current_bid": null,
        "final_price": null,
        "is_closed": true,
        "is_sold": null,
        "number_of_bids": null,
        "reserve_met": false,
        "result_visible": false,
        "starting_bid": {
          "amount": 95000,
          "currency": "USD"
        }
      },
      "creators": null,
      "estimate": {
        "currency": "USD",
        "high": 180000,
        "low": 120000,
        "upon_request": false
      },
      "images": [
        {
          "height": 1535,
          "title": "N12500_DH42L_T1_RX_01.jpg",
          "url": "https://sothebys-md.brightspotcdn.com/dims4/default/4a605e8/2147483647/strip/false/crop/5313x7965+0+0/resize/1024x1535!/quality/90/?url=http%3A%2F%2Fsothebys...",
          "width": 1024
        }
      ],
      "lot_id": "3e40ce96-7496-4fca-9520-b5e08a09d14a",
      "lot_number": "1",
      "sale_number": "N12500",
      "session_id": 0,
      "slug": "an-iznik-pottery-tile-turkey-circa-1580",
      "subtitle": null,
      "tags": [],
      "title": "An Iznik Pottery Tile, Turkey, circa 1580",
      "url": "https://www.sothebys.com/en/buy/auction/2026/magnum-opus-evening-auction/an-iznik-pottery-tile-turkey-circa-1580",
      "withdrawn_state": "NotAffected"
    }
  ],
  "next_offset": 48,
  "observed_at_ms": 1798477439982,
  "offset": 0,
  "total_count": 64
}
```

### Response fields

| Field | Meaning |
|---|---|
| `auction_id` | The unique UUID of the auction containing the returned lots. |
| `total_count` | The total number of lots offered within the specified auction. |
| `next_offset` | The zero-based index to pass in subsequent requests for pagination, or null when the last page is reached. |
| `lots[].lot_id` | The unique UUID for the individual lot, used to query detailed lot endpoints. |
| `lots[].lot_number` | The catalogue lot number as a string. |
| `lots[].estimate.low` | The low estimate price in the currency specified by estimate.currency. |
| `lots[].estimate.high` | The high estimate price in the currency specified by estimate.currency. |
| `lots[].bid_state.is_closed` | A boolean indicating whether bidding for this specific lot has ended. |
| `lots[].bid_state.starting_bid.amount` | The opening bid amount required for the lot. |
| `lots[].withdrawn_state` | The withdrawal status of the lot from the sale, such as 'NotAffected'. |

### Notes

- The `auction_id` parameter must be a valid 36-character UUID pattern.
- Paginate through results using `offset` and `limit`; pass the value returned in `next_offset` until it returns `null`.
- Detailed descriptions, condition reports, and complete provenance for any item can be retrieved by passing `lots[].lot_id` to [sothebys/lot](lot.md).
- Data comes from Sotheby's and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sothebys/auction-lots.json`](../../../catalog/models/sothebys/auction-lots.json) · Store page: https://www.sandbase.ai/model/sothebys/auction-lots
