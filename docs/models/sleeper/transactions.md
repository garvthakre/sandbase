# Sleeper Transactions API: pricing, parameters and code examples

`sleeper/transactions` · data API · Sleeper · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sleeper.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sleeper%2Ftransactions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

See who was picked up or dropped, or which waiver claims failed.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sleeper%2Ftransactions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sleeper%2Ftransactions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sleeper/transactions", "league_id": "1383225688680583168", "week": 6}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sleeper/transactions', {'league_id': '1383225688680583168', 'week': 6})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sleeper/transactions", {
  "league_id": "1383225688680583168",
  "week": 6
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
	result, err := c.Run(ctx, "sleeper/transactions", sandbase.Params{
		"league_id": "1383225688680583168",
		"week": 6,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sleeper/transactions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `week` | number | yes | League week (leg).  |
| `league_id` | string | yes | Sleeper league id (digits), from a sleeper.com/leagues/<id> URL or the Sleeper app. Pattern: ^[0-9]{6,20}$.  |

## Details

This API returns player adds, drops, waiver claims, and trades for a specific week in a Sleeper fantasy league. It requires a valid numeric Sleeper league ID and a target week number. Results include transaction details such as completion status, associated rosters, and FAAB waiver bids.

### Use cases

- Track which players were picked up or dropped by rosters during a given matchup week.
- Audit FAAB spending and bid amounts across completed or failed waiver claims.
- Review trade activity and player exchanges between rosters in the league.
- Identify failed waiver claims to see contested player demand.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sleeper/transactions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"league_id": "1383225688680583168", "week": 6}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `league_id` | string | Yes | Sleeper league id (digits), from a sleeper.com/leagues/<id> URL or the Sleeper app. Pattern: ^[0-9]{6,20}$. |
| `week` | number | Yes | League week (leg). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "league_id": "1383225688680583168",
  "observed_at_ms": 1798478320065,
  "transactions": [
    {
      "adds": [
        {
          "player_id": "9501",
          "roster_id": 1
        }
      ],
      "created_ms": 1792542493190,
      "draft_pick_count": 0,
      "drops": [
        {
          "player_id": "11630",
          "roster_id": 1
        }
      ],
      "roster_ids": [
        1
      ],
      "status": "complete",
      "status_updated_ms": 1792595124450,
      "transaction_id": "1418429659145609216",
      "type": "waiver",
      "waiver_bid": 2
    }
  ],
  "week": 6
}
```

### Response fields

| Field | Meaning |
|---|---|
| `league_id` | The unique numeric identifier of the Sleeper league as a string. |
| `week` | The league week number associated with the transaction records. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the data was retrieved. |
| `transactions[].transaction_id` | The unique identifier string for the specific transaction event. |
| `transactions[].type` | The method of transaction, such as 'waiver' or 'free_agent'. |
| `transactions[].status` | The execution outcome of the transaction, such as 'complete' or 'failed'. |
| `transactions[].adds[].player_id` | The string identifier of the player added to a roster. |
| `transactions[].drops[].player_id` | The string identifier of the player dropped from a roster. |
| `transactions[].roster_ids[]` | Integer IDs of the league rosters involved in the transaction. |
| `transactions[].waiver_bid` | The FAAB dollar amount bid for a waiver claim, or null for non-waiver transactions. |

### Notes

- Weeks with no transaction activity return an empty array for the 'transactions' field.
- An invalid or unrecognized league ID returns a 'not_found' error.
- Roster IDs can be mapped to league managers and team owners using the [sleeper/league-rosters](league-rosters.md) API.
- Data comes from Sleeper and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sleeper/transactions.json`](../../../catalog/models/sleeper/transactions.json) · Store page: https://www.sandbase.ai/model/sleeper/transactions
