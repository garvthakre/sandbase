# GMGN Wallet Profile API: pricing, parameters and code examples

`gmgn/wallet-profile` · data API · GMGN · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gmgn.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gmgn%2Fwallet-profile#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Profile a wallet from wallet_rank, token_holders, token_trades or a gmgn.ai address URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gmgn%2Fwallet-profile#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gmgn%2Fwallet-profile#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gmgn/wallet-profile", "address_param": "G8xsXadFYDrjqxbzaj7TXFsAzKPEuY6gXy9sDcf3DkR1", "chain": "sol", "period": "7d"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gmgn/wallet-profile', {'address_param': 'G8xsXadFYDrjqxbzaj7TXFsAzKPEuY6gXy9sDcf3DkR1', 'chain': 'sol', 'period': '7d'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gmgn/wallet-profile", {
  "address_param": "G8xsXadFYDrjqxbzaj7TXFsAzKPEuY6gXy9sDcf3DkR1",
  "chain": "sol",
  "period": "7d"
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
	result, err := c.Run(ctx, "gmgn/wallet-profile", sandbase.Params{
		"address_param": "G8xsXadFYDrjqxbzaj7TXFsAzKPEuY6gXy9sDcf3DkR1",
		"chain": "sol",
		"period": "7d",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gmgn/wallet-profile` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternative to chain+address: a gmgn.ai address page URL such as https://gmgn.ai/sol/address/<wallet>. Pattern: ^https?://(www\.)?gmgn\.ai/.  |
| `chain` | string |  | Chain slug as gmgn.ai uses it in its URLs (sol, eth, base, bsc, tron, monad). Default sol.  |
| `period` | string |  | Period.  |
| `address_param` | string |  | Wallet address on `chain`: base58 for sol/tron, 0x-prefixed hex for EVM chains. Pattern: ^(0x[0-9a-fA-F]{40}\|[1-9A-HJ-NP-Za-km-z]{32,44})$.  |

## Details

This endpoint returns historical trading statistics, balance metrics, funding origins, and tags for a single wallet address over a specified time window. It accepts a target chain and address or a direct gmgn.ai profile URL, along with a timeframe parameter such as 7d. If gmgn.ai has no recorded activity for the address, it returns a not-found error.

### Use cases

- Inspect the profitability and win rate of a wallet discovered in trader leaderboards.
- Verify the initial funding exchange or source wallet before following a copy-trading target.
- Evaluate a trader's risk profile by checking the distribution of trades across PnL performance buckets.
- Check developer address history and total tokens deployed by creator wallets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gmgn/wallet-profile" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"address_param": "G8xsXadFYDrjqxbzaj7TXFsAzKPEuY6gXy9sDcf3DkR1", "chain": "sol", "period": "7d"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | No | Wallet address on `chain`: base58 for sol/tron, 0x-prefixed hex for EVM chains. Pattern: ^(0x[0-9a-fA-F]{40}/[1-9A-HJ-NP-Za-km-z]{32,44})$. |
| `chain` | string | No | Chain slug as gmgn.ai uses it in its URLs (sol, eth, base, bsc, tron, monad). Default sol. |
| `period` | string | No | Period. |
| `url` | string | No | Alternative to chain+address: a gmgn.ai address page URL such as https://gmgn.ai/sol/address/<wallet>. Pattern: ^https?://(www\.)?gmgn\.ai/. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "G8xsXadFYDrjqxbzaj7TXFsAzKPEuY6gXy9sDcf3DkR1",
  "all_pnl": 0.057649473462218416,
  "avatar": null,
  "avg_holding_period": 0,
  "balance": 0.005638002,
  "buy": 0,
  "chain": "sol",
  "creator_created_count": 139,
  "ens": null,
  "follow_count": 83,
  "followers_count": 0,
  "fund_from": "Binance",
  "fund_from_ts": 1790367471,
  "gas_cost": 0,
  "history_bought_cost": 0,
  "is_contract": false,
  "last_active_timestamp": 1795294961,
  "name": null,
  "observed_at_ms": 1798477659702,
  "period": "7d",
  "pnl": 0,
  "pnl_buckets": {
    "gt_5x": 0,
    "lt_2x": 0,
    "lt_minus_50pct": 0,
    "minus_50pct_to_0": 0,
    "x2_to_5x": 0
  },
  "profit_num": 0,
  "realized_profit": 15238.428613870745,
  "remark_count": 105,
  "sell": 0,
  "source_url": "https://gmgn.ai/sol/address/G8xsXadFYDrjqxbzaj7TXFsAzKPEuY6gXy9sDcf3DkR1",
  "tags": [
    "gmgn"
  ],
  "token_avg_cost": 0,
  "token_num": 0,
  "token_sold_avg_profit": 0,
  "total_profit": 15238.428613870745,
  "total_profit_pnl": 0.028400905566949835,
  "total_value": 0,
  "total_volume": 551785.7079937127,
  "twitter_fans_num": 0,
  "twitter_name": null,
  "twitter_username": null,
  "unrealized_pnl": 0,
  "unrealized_profit": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `realized_profit` | Cumulative net realized profit in USD across closed positions over the selected period. |
| `all_pnl` | Overall profit-and-loss ratio across the wallet's entire history, represented as a decimal fraction. |
| `balance` | Current balance of the chain's native currency held in the wallet. |
| `fund_from` | Name of the entity, exchange, or known address that provided the wallet's initial funding. |
| `fund_from_ts` | Unix timestamp in seconds when the wallet received its initial funding transaction. |
| `pnl_buckets.gt_5x` | Count of traded tokens that yielded a return greater than 5x. |
| `tags[]` | Classification labels assigned to the wallet based on platform usage, exchange affiliations, or trading tools. |
| `total_volume` | Total trading volume executed by the wallet in USD during the selected period. |

### Notes

- Query targets using either `chain` and `address_param`, or pass a direct link using `url`.
- Supported `chain` values include `sol`, `eth`, `base`, `bsc`, `tron`, and `monad`, defaulting to `sol`.
- Addresses that have no indexed trading activity on gmgn.ai will return a not-found status.
- Use wallet addresses identified in [gmgn/token-holders](token-holders.md) or [gmgn/wallet-rank](wallet-rank.md) to inspect individual profiles.
- Data comes from GMGN and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gmgn/wallet-profile.json`](../../../catalog/models/gmgn/wallet-profile.json) · Store page: https://www.sandbase.ai/model/gmgn/wallet-profile
