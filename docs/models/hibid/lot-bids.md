# HiBid Lot Bids API: pricing, parameters and code examples

`hibid/lot-bids` · data API · HiBid · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hibid.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hibid%2Flot-bids#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To see how a lot is being bid on.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hibid%2Flot-bids#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hibid%2Flot-bids#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hibid/lot-bids", "lot_id": "321978659"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hibid/lot-bids', {'lot_id': '321978659'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hibid/lot-bids", {
  "lot_id": "321978659"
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
	result, err := c.Run(ctx, "hibid/lot-bids", sandbase.Params{
		"lot_id": "321978659",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hibid/lot-bids` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A lot page URL, https://hibid.com/lot/{id}/{slug} or with HiBid's region prefix (https://hibid.com/alberta/lot/{id}/{slug}).  |
| `lot_id` | string |  | HiBid lot id (eventItemId). Pattern: ^[0-9]{1,12}$.  |

## Details

This API returns the public bid history and current bidding status for a single HiBid auction lot. It provides individual bid records with masked bidder identifiers alongside high bid figures, reserve status, and remaining time. Requests require either a numeric lot ID or a valid HiBid lot URL.

### Use cases

- Track price escalation and bidding frequency on an active lot leading up to auction close.
- Verify whether a closed lot met its reserve and check its final realized price.
- Inspect bidding sequences using bid timestamps and masked bidder IDs.
- Monitor the next minimum required bid and time remaining for automated lot tracking.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hibid/lot-bids" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"lot_id": "321978659"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `lot_id` | string | No | HiBid lot id (eventItemId). Pattern: ^[0-9]{1,12}$. |
| `url` | string | No | A lot page URL, https://hibid.com/lot/{id}/{slug} or with HiBid's region prefix (https://hibid.com/alberta/lot/{id}/{slug}). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bid_count": 15,
  "bids": [
    {
      "amount": 786,
      "bidder_mask": "Tz****%",
      "count": 6,
      "placed_at": "10/20/2026 2:56 PM"
    }
  ],
  "currency": "USD",
  "disclaimer": "In the case of a tie bid, precedence is given to the earliest bid",
  "lead": "Xbox Consoles, Play Station Consoles, Games",
  "lot_id": "321978659",
  "lot_number": "212",
  "observed_at_ms": 1798477224722,
  "state": {
    "bid_count": 0,
    "buy_now": 0,
    "high_bid": 786,
    "is_archived": true,
    "is_closed": true,
    "is_live": false,
    "min_bid": 0,
    "price_realized": 786,
    "price_realized_message": null,
    "reserve_satisfied": true,
    "show_reserve_status": true,
    "status": "CLOSED",
    "time_left_seconds": 0
  },
  "url": "https://hibid.com/lot/321978659"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `bid_count` | Total number of bids recorded for the lot. |
| `bids[].amount` | Monetary value of the placed bid in the lot's currency. |
| `bids[].bidder_mask` | Masked bidder username or identifier as displayed on HiBid. |
| `bids[].placed_at` | Timestamp showing when the bid was placed, formatted as MM/DD/YYYY H:MM AM/PM. |
| `state.high_bid` | Current winning or highest bid amount on the lot. |
| `state.min_bid` | Minimum amount required for the next valid bid. |
| `state.price_realized` | Final hammer price recorded after the lot has closed. |
| `state.reserve_satisfied` | Boolean indicating whether the seller's reserve price has been met. |
| `state.time_left_seconds` | Time remaining until bidding ends, expressed in seconds. |

### Notes

- Requests accept either `lot_id` (a numeric string of 1 to 12 digits) or a full HiBid lot `url` (including regional subdomains).
- Bidder identities are masked by HiBid at the source and cannot be de-anonymized.
- This is a read-only data endpoint and does not support placing bids or altering lot state.
- To retrieve full catalog item details and auction metadata rather than bid histories, use [hibid/lot](lot.md).
- Data comes from HiBid and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hibid/lot-bids.json`](../../../catalog/models/hibid/lot-bids.json) · Store page: https://www.sandbase.ai/model/hibid/lot-bids
