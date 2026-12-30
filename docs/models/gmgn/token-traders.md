# GMGN Token Traders API: pricing, parameters and code examples

`gmgn/token-traders` · data API · GMGN · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gmgn.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gmgn%2Ftoken-traders#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Who made (or lost) the most on a token.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gmgn%2Ftoken-traders#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gmgn%2Ftoken-traders#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gmgn/token-traders", "address_param": "9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gmgn/token-traders', {'address_param': '9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gmgn/token-traders", {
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
	result, err := c.Run(ctx, "gmgn/token-traders", sandbase.Params{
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

Same call via the path form: `POST /v1/api/gmgn/token-traders` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `chain` | string |  | Chain slug as gmgn.ai uses it in its URLs (sol, eth, base, bsc, tron, monad). Default sol.  |
| `limit` | number |  | Traders to return (1-100).  |
| `sort_by` | string |  | Server-side order; values verified against the site.  |
| `direction` | string |  | Direction.  |
| `address_param` | string | yes | Token contract/mint address on `chain`: base58 for sol/tron, 0x-prefixed hex for EVM chains. Pattern: ^(0x[0-9a-fA-F]{40}\|[1-9A-HJ-NP-Za-km-z]{32,44})$.  |

## Details

This API returns the top trading wallets for a specific token ranked by realized and total profit or loss. It requires a token contract address and chain identifier, with optional parameters to control sorting direction and result count.

### Use cases

- Identify the most profitable traders and smart money addresses for a specific token.
- Track wallets with the highest net losses to evaluate distribution and exit liquidity.
- Analyze historical buy and sell transaction counts and execution volumes for top performers.
- Flag insider or whale wallets using behavioral tags such as bundler, whale, or KOL.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gmgn/token-traders" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"address_param": "9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump", "chain": "sol", "direction": "desc", "limit": 20, "sort_by": "profit"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | Yes | Token contract/mint address on `chain`: base58 for sol/tron, 0x-prefixed hex for EVM chains. Pattern: ^(0x[0-9a-fA-F]{40}/[1-9A-HJ-NP-Za-km-z]{32,44})$. |
| `chain` | string | No | Chain slug as gmgn.ai uses it in its URLs (sol, eth, base, bsc, tron, monad). Default sol. |
| `direction` | string | No | Direction. |
| `limit` | number | No | Traders to return (1-100). |
| `sort_by` | string | No | Server-side order; values verified against the site. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump",
  "chain": "sol",
  "count": 20,
  "observed_at_ms": 1798477687698,
  "source_url": "https://gmgn.ai/sol/token/9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump",
  "traders": [
    {
      "account_address": "E6J24h4Xbe7UxDqnGqBUuzQePsDWTVZv2rpun2fioxeb",
      "address": "53AidoqYzsowBHwUaiXRzAJdccfXYPAu5ZBEcdob9Hnd",
      "amount_percentage": 0,
      "avg_cost": 0.18521772404116696,
      "avg_sold": 1.0890361229057697,
      "balance": 0,
      "buy_tx_count": 61,
      "buy_volume": 1045737.330763905,
      "cost": 0,
      "end_holding_at": 1737584909,
      "is_new": false,
      "is_on_curve": true,
      "is_suspicious": false,
      "last_active_timestamp": 1737584909,
      "maker_token_tags": [
        "whale"
      ],
      "name": null,
      "native_transfer": {
        "amount": 0.333396638,
        "from_address": "Duskgc6ZjVa338a9bGgbsAe6jtYzq2Fwd8cGLg9wqeAQ",
        "name": null,
        "timestamp": 1775585322
      },
      "netflow_usd": -4343048.466790155,
      "profit": 4676310.767270791,
      "profit_change": 6.563473200473518,
      "realized_profit": 4676310.767270791,
      "sell_tx_count": 54,
      "sell_volume": 5388785.79755406,
      "source_url": "https://gmgn.ai/sol/address/53AidoqYzsowBHwUaiXRzAJdccfXYPAu5ZBEcdob9Hnd",
      "start_holding_at": 1729487865,
      "tags": [],
      "twitter_username": null,
      "unrealized_profit": 0,
      "usd_value": 0,
      "wallet_tag": "TOP1"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of trader records returned in the current response. |
| `traders[].address` | The public wallet address of the trader. |
| `traders[].profit` | Total profit generated by the wallet on this token in USD, combining realized and unrealized gains. |
| `traders[].realized_profit` | Total profit locked in from completed sell transactions in USD. |
| `traders[].unrealized_profit` | Paper profit or loss on the currently held token balance in USD. |
| `traders[].buy_volume` | Cumulative purchase volume for this token by the wallet in USD. |
| `traders[].sell_volume` | Cumulative sales volume for this token by the wallet in USD. |
| `traders[].maker_token_tags` | List of categorical tags assigned to the wallet based on its activity, such as whale, diamond_hands, or bundler. |
| `traders[].start_holding_at` | Unix timestamp in seconds when the wallet acquired its first position in the token. |
| `traders[].wallet_tag` | The leaderboard ranking label assigned to the wallet for this token, such as TOP1. |

### Notes

- The address parameter must be a base58 string for Solana or Tron, or a 0x-prefixed hex string for EVM chains.
- Results are limited to a single page containing up to 100 traders with no continuation cursor; for full holder lists, use [gmgn/token-holders](token-holders.md).
- To inspect recent raw transactions for these traders, use [gmgn/token-trades](token-trades.md).
- Data comes from GMGN and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gmgn/token-traders.json`](../../../catalog/models/gmgn/token-traders.json) · Store page: https://www.sandbase.ai/model/gmgn/token-traders
