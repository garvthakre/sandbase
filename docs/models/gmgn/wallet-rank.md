# GMGN Wallet Rank API: pricing, parameters and code examples

`gmgn/wallet-rank` · data API · GMGN · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gmgn.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gmgn%2Fwallet-rank#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find top-performing wallets to inspect with wallet_profile or dev_created_tokens.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gmgn%2Fwallet-rank#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gmgn%2Fwallet-rank#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gmgn/wallet-rank"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gmgn/wallet-rank', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gmgn/wallet-rank", {});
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
	result, err := c.Run(ctx, "gmgn/wallet-rank", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gmgn/wallet-rank` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `chain` | string |  | Chain slug as gmgn.ai uses it in its URLs (sol, eth, base, bsc, tron, monad). Default sol.  |
| `limit` | number |  | Maximum wallets (the site returns 100 per call).  |
| `period` | string |  | Leaderboard window.  |
| `sort_by` | string |  | Ranking field.  |

## Details

This API returns a ranked leaderboard of trader wallets on a given blockchain based on metrics like profit-and-loss, realized profits, and win rates. It takes optional parameters for the blockchain network, time period, sorting metric, and result count limit.

### Use cases

- Identify high-performing trader wallets on a specific chain over 1-day, 7-day, or 30-day windows.
- Export top wallet addresses to inspect their full historical holdings and trades using gmgn/wallet-profile.
- Evaluate smart-money holding patterns by analyzing average holding periods and trade counts.
- Filter active wallets by behavioral tags such as smart_degen or pumpfun.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gmgn/wallet-rank" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | string | No | Chain slug as gmgn.ai uses it in its URLs (sol, eth, base, bsc, tron, monad). Default sol. |
| `limit` | number | No | Maximum wallets (the site returns 100 per call). |
| `period` | string | No | Leaderboard window. |
| `sort_by` | string | No | Ranking field. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chain": "sol",
  "count": 20,
  "observed_at_ms": 1798474572806,
  "period": "7d",
  "sort_by": "pnl_7d",
  "wallets": [
    {
      "address": "2MpbvBtL8duQcuK653pq1piUj2KEoTzokpYdpDE7Fuzv",
      "avg_cost_7d": 6725.51778557088,
      "avg_holding_period_7d": 36360.5,
      "balance": 0.01,
      "buy_7d": 20,
      "chain": "sol",
      "daily_profit_7d": [
        {
          "profit": 33009.36361612789,
          "timestamp": 1797811200
        }
      ],
      "ens": null,
      "follow_count": 368,
      "last_active": 1798463607,
      "name": null,
      "pnl_1d": 1.0464980599757743,
      "pnl_30d": 1.4043248175814114,
      "pnl_7d": 1.3628368167450284,
      "realized_profit_1d": 9457.01641615464,
      "realized_profit_30d": 633370.5232673439,
      "realized_profit_7d": 184353.46484652447,
      "remark_count": 136,
      "sell_7d": 342,
      "source_url": "https://gmgn.ai/sol/address/2MpbvBtL8duQcuK653pq1piUj2KEoTzokpYdpDE7Fuzv",
      "tags": [
        "smart_degen"
      ],
      "twitter_name": null,
      "twitter_username": null,
      "txs_7d": 362,
      "volume_7d": 454135.6759858212,
      "winrate_1d": 1,
      "winrate_30d": 0.979591836734694,
      "winrate_7d": 0.95
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of wallet records returned in this response. |
| `wallets[].address` | The on-chain public address of the ranked wallet. |
| `wallets[].pnl_7d` | The 7-day profit and loss expressed as a decimal ratio (for example, 1.36 represents a 136% return). |
| `wallets[].realized_profit_7d` | Total realized profit in USD generated by the wallet over the last 7 days. |
| `wallets[].winrate_7d` | Fraction of profitable trades out of all closed trades over the last 7 days, bounded between 0 and 1. |
| `wallets[].daily_profit_7d[].profit` | Net profit earned on a specific day in USD. |
| `wallets[].daily_profit_7d[].timestamp` | Unix timestamp in seconds marking the start of the 24-hour profit window. |
| `wallets[].avg_holding_period_7d` | Average duration the wallet held tokens over the last 7 days, measured in seconds. |
| `wallets[].tags[]` | Classification labels assigned to the wallet based on trading behavior (such as 'smart_degen' or 'pumpfun'). |

### Notes

- The chain parameter accepts network slugs including 'sol', 'eth', 'base', 'bsc', 'tron', and 'monad', defaulting to 'sol'.
- The maximum number of wallets returned per request is capped at 100.
- Individual addresses retrieved from this leaderboard can be further analyzed using [gmgn/wallet-profile](wallet-profile.md) or [gmgn/dev-created-tokens](dev-created-tokens.md).
- Data comes from GMGN and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gmgn/wallet-rank.json`](../../../catalog/models/gmgn/wallet-rank.json) · Store page: https://www.sandbase.ai/model/gmgn/wallet-rank
