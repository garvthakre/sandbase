# GMGN Token Holders API: pricing, parameters and code examples

`gmgn/token-holders` · data API · GMGN · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gmgn.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gmgn%2Ftoken-holders#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Holder concentration and who holds a token.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gmgn%2Ftoken-holders#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gmgn%2Ftoken-holders#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gmgn/token-holders", "address_param": "9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gmgn/token-holders', {'address_param': '9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gmgn/token-holders", {
  "address_param": "9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump"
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
	result, err := c.Run(ctx, "gmgn/token-holders", sandbase.Params{
		"address_param": "9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gmgn/token-holders` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `chain` | string |  | Chain slug as gmgn.ai uses it in its URLs (sol, eth, base, bsc, tron, monad). Default sol.  |
| `limit` | number |  | Holders to return (1-100).  |
| `sort_by` | string |  | Server-side order; the site rejects other columns (usd_value, cost) with 400.  |
| `direction` | string |  | Direction.  |
| `address_param` | string | yes | Token contract/mint address on `chain`: base58 for sol/tron, 0x-prefixed hex for EVM chains. Pattern: ^(0x[0-9a-fA-F]{40}\|[1-9A-HJ-NP-Za-km-z]{32,44})$.  |

## Details

This API retrieves a list of the top wallet holders for a specific token contract on supported blockchains. It requires the token contract address and accepts optional parameters for chain slug, sort order, and result limit. For each holder, the endpoint provides current token balances, supply percentages, realized and unrealized profit metrics, behavioral tags, and initial funding details.

### Use cases

- Analyze token distribution concentration by measuring the supply percentage held by top wallets.
- Identify major holders that received tokens via external transfers rather than open-market DEX purchases.
- Track unrealized and realized profit or loss metrics across a token's largest holders.
- Detect exchange-funded or fresh wallets holding significant portions of a token's supply.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gmgn/token-holders" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"address_param": "9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | Yes | Token contract/mint address on `chain`: base58 for sol/tron, 0x-prefixed hex for EVM chains. Pattern: ^(0x[0-9a-fA-F]{40}/[1-9A-HJ-NP-Za-km-z]{32,44})$. |
| `chain` | string | No | Chain slug as gmgn.ai uses it in its URLs (sol, eth, base, bsc, tron, monad). Default sol. |
| `direction` | string | No | Direction. |
| `limit` | number | No | Holders to return (1-100). |
| `sort_by` | string | No | Server-side order; the site rejects other columns (usd_value, cost) with 400. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump",
  "chain": "sol",
  "count": 20,
  "holders": [
    {
      "account_address": "5uFEy2hG2bAogXRVWwUNQUkPqcNUgg1iLUsSAmCUn8J6",
      "address": "CLNEVwuSAiGsvPtE74yLhda4beNfd8qfZXVKkUcAJZDL",
      "amount_percentage": 0.046736968043493435,
      "avg_cost": null,
      "avg_sold": null,
      "balance": 46732911.555075,
      "buy_tx_count": 0,
      "buy_volume": 0,
      "cost": 3125059.6483967537,
      "end_holding_at": null,
      "is_new": false,
      "is_on_curve": true,
      "is_suspicious": false,
      "last_active_timestamp": 1798345722,
      "maker_token_tags": [
        "top_holder"
      ],
      "name": null,
      "native_transfer": {
        "amount": 10000,
        "from_address": "u6PJ8DtQuPFnfmwHbGFULQ4u4EgjDiyYKjVEsynXq2w",
        "name": "Gate.io",
        "timestamp": 1793694528
      },
      "netflow_usd": 0,
      "profit": -2964304.962825906,
      "profit_change": -0.17509496781682363,
      "realized_profit": -2861005.3296904624,
      "sell_tx_count": 0,
      "sell_volume": 0,
      "source_url": "https://gmgn.ai/sol/address/CLNEVwuSAiGsvPtE74yLhda4beNfd8qfZXVKkUcAJZDL",
      "start_holding_at": 1793696743,
      "tags": [],
      "twitter_username": null,
      "unrealized_profit": -103299.63313544355,
      "usd_value": 3021760.01526131,
      "wallet_tag": "TOP1"
    }
  ],
  "observed_at_ms": 1798474562000,
  "source_url": "https://gmgn.ai/sol/token/9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `holders[].address` | The wallet address holding the token. |
| `holders[].amount_percentage` | The share of the token's total supply owned by the wallet, expressed as a decimal fraction between 0 and 1. |
| `holders[].balance` | The raw quantity of tokens currently held in the wallet. |
| `holders[].cost` | Total estimated cost basis of the held tokens in USD. |
| `holders[].usd_value` | Current USD market value of the wallet's token holdings. |
| `holders[].maker_token_tags[]` | Categorization labels applied to the holder, such as diamond_hands, transfer_in, or top_holder. |
| `holders[].native_transfer` | Initial native asset transfer details for the wallet, including sender address, exchange name if identified, amount, and timestamp. |
| `holders[].profit` | Total net profit or loss generated by the wallet on this token in USD, including realized and unrealized gains. |
| `holders[].start_holding_at` | Unix timestamp in seconds indicating when the wallet first acquired or held the token. |

### Notes

- Accepts a `limit` between 1 and 100, returning a single unpaginated page of results without cursor continuation.
- The `address_param` requires a base58 address for Solana or Tron, or a 0x-prefixed hexadecimal string for EVM chains.
- Sorting is constrained to supported fields such as `amount_percentage`; unaccepted sort keys return an HTTP 400 error.
- To inspect wallet transaction history beyond balance summaries, use [gmgn/token-trades](token-trades.md) or view individual trader profiles with [gmgn/wallet-profile](wallet-profile.md).
- Data comes from GMGN and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gmgn/token-holders.json`](../../../catalog/models/gmgn/token-holders.json) · Store page: https://www.sandbase.ai/model/gmgn/token-holders
