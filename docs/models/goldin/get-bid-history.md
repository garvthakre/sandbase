# Goldin Get Bid History API: pricing, parameters and code examples

`goldin/get-bid-history` · data API · Goldin · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/goldin.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=goldin%2Fget-bid-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_lots or get_lot, with the lot_id, to see how a price was reached.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=goldin%2Fget-bid-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=goldin%2Fget-bid-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "goldin/get-bid-history", "lot_id": "202508-0514-2904-bc78348b-4f91-4563-96d0-75c513529354"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('goldin/get-bid-history', {'lot_id': '202508-0514-2904-bc78348b-4f91-4563-96d0-75c513529354'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("goldin/get-bid-history", {
  "lot_id": "202508-0514-2904-bc78348b-4f91-4563-96d0-75c513529354"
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
	result, err := c.Run(ctx, "goldin/get-bid-history", sandbase.Params{
		"lot_id": "202508-0514-2904-bc78348b-4f91-4563-96d0-75c513529354",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/goldin/get-bid-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lot_id` | string | yes | Pattern: ^[A-Za-z0-9_-]{1,80}$.  |
| `auction_id` | string |  | Optional; when given it must be the lot's auction. Otherwise taken from the lot record. Pattern: ^[A-Za-z0-9_-]{1,80}$.  |

## Details

This API retrieves the full bid ladder and summary metadata for a specific live or completed Goldin auction lot. It returns each bid amount and timestamp ordered from newest to oldest. Requests require a valid lot_id, with an optional auction_id.

### Use cases

- Analyze bid frequency and acceleration curves as an auction approaches its closing time.
- Verify the step-by-step price increments that resulted in a completed lot's final hammer price.
- Track live pricing updates and total bid counts for active collectible auctions.
- Detect sudden price jumps or extended bidding wars on high-value items.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/goldin/get-bid-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"lot_id": "202508-0514-2904-bc78348b-4f91-4563-96d0-75c513529354"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `auction_id` | string | No | Optional; when given it must be the lot's auction. Otherwise taken from the lot record. Pattern: ^[A-Za-z0-9_-]{1,80}$. |
| `lot_id` | string | Yes | Pattern: ^[A-Za-z0-9_-]{1,80}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "auction_id": "202512-1918-3018-925819e2-7bfc-4e60-a624-05d1e2f2d4a3",
  "bids": [
    {
      "amount": 13300000,
      "timestamp": "2026-02-16T05:44:45.981978"
    }
  ],
  "count": 97,
  "currency": "USD",
  "current_price": 13300000,
  "lot_id": "202508-0514-2904-bc78348b-4f91-4563-96d0-75c513529354",
  "number_of_bids": 97,
  "observed_at_ms": 1798474391646,
  "status": "Completed_Sold",
  "title": "Logan Paul's World-Record-Holding Pikachu Illustrator as Seen on King of Collectibles: The Goldin Touch - PSA GEM MT 10 - Pop 1 - Includes Custom Diamond Nec...",
  "url": "https://goldin.co/item/logan-paul-personally-owned-1998-pokemon-japanese-corocoro-promo-raretua0w"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `auction_id` | Identifier of the auction event containing the lot. |
| `bids[].amount` | Monetary value of the placed bid in the specified currency. |
| `bids[].timestamp` | ISO 8601 UTC timestamp indicating when the bid was recorded. |
| `current_price` | The highest active or final bid amount for the lot. |
| `currency` | Three-letter currency code for all bid values, such as USD. |
| `number_of_bids` | Total count of bids submitted on the lot. |
| `status` | Auction state of the item, such as Completed_Sold. |
| `observed_at_ms` | Epoch timestamp in milliseconds indicating when this record was retrieved. |

### Notes

- Both lot_id and optional auction_id must conform to the regex pattern ^[A-Za-z0-9_-]{1,80}$.
- Bids are ordered with the most recent entry first, and individual bidder identities are withheld.
- If an invalid or non-existent lot_id is supplied, the API returns a not found response instead of an empty bids list.
- You can find valid lot identifiers using [goldin/search-lots](search-lots.md) or [goldin/get-lot](get-lot.md).
- Data comes from Goldin and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/goldin/get-bid-history.json`](../../../catalog/models/goldin/get-bid-history.json) · Store page: https://www.sandbase.ai/model/goldin/get-bid-history
