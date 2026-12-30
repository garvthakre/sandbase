# GMGN Trending Tokens API: pricing, parameters and code examples

`gmgn/trending-tokens` · data API · GMGN · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gmgn.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gmgn%2Ftrending-tokens#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Token discovery: what is trading most right now on sol, bsc, base, eth, monad or tron.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gmgn%2Ftrending-tokens#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gmgn%2Ftrending-tokens#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gmgn/trending-tokens"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gmgn/trending-tokens', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gmgn/trending-tokens", {});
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
	result, err := c.Run(ctx, "gmgn/trending-tokens", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gmgn/trending-tokens` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `chain` | string |  | Chain slug as gmgn.ai uses it in its URLs (sol, eth, base, bsc, tron, monad). Default sol.  |
| `limit` | number |  | Maximum tokens.  |
| `period` | string |  | Ranking window.  |
| `sort_by` | string |  | Ranking field.  |
| `direction` | string |  | Direction.  |

## Details

This endpoint returns ranked lists of trending tokens for a selected blockchain based on market activity. It accepts filtering parameters such as target chain, ranking time window, sorting metric, direction, and result limit.

### Use cases

- Identify high-momentum tokens with rapid volume or swap spikes over the last hour.
- Filter for newly launched tokens that exhibit low rug risk and renounced mint authority.
- Track sniper and smart degen bot presence across active decentralized exchange pairs.
- Feed newly discovered trending contract addresses into downstream endpoints for detailed trade analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gmgn/trending-tokens" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | string | No | Chain slug as gmgn.ai uses it in its URLs (sol, eth, base, bsc, tron, monad). Default sol. |
| `direction` | string | No | Direction. |
| `limit` | number | No | Maximum tokens. |
| `period` | string | No | Ranking window. |
| `sort_by` | string | No | Ranking field. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chain": "sol",
  "count": 20,
  "direction": "desc",
  "observed_at_ms": 1798474571224,
  "period": "1h",
  "sort_by": "swaps",
  "tokens": [
    {
      "address": "3Ky4tHxpiaFrSwE3uM9Am4zTBCHf8rRU1LSrrp32pump",
      "bot_degen_count": 19,
      "bot_degen_rate": 0.0813,
      "bundler_rate": 0,
      "burn_ratio": 0,
      "burn_status": "burn",
      "buys": 8911,
      "chain": "sol",
      "creation_timestamp": 1798429294,
      "creator": "4MUizXRtKDg2cNaLnVX4pfWaqhcMiYqh4BW7Gsggjzhe",
      "creator_token_status": "creator_close",
      "dev_team_hold_rate": 0,
      "exchange": "pump_amm",
      "holder_count": 6336,
      "hot_level": 3,
      "is_honeypot": false,
      "is_wash_trading": false,
      "launchpad": "pump",
      "launchpad_platform": "Pump.fun",
      "launchpad_status": "1",
      "liquidity": 24667.9,
      "logo": "https://gmgn.ai/external-res/e344bec67b01c06127057dcb606f4e1b_v2.webp",
      "market_cap": 160091,
      "name": "Troll Clawd",
      "open_timestamp": 1798429294,
      "price": 0.0001607,
      "price_change_percent": 10.1923,
      "price_change_percent_1h": 10.1923,
      "price_change_percent_1m": -4.64504,
      "price_change_percent_5m": -11.4486,
      "rank": 1,
      "renounced_freeze_account": true,
      "renounced_mint": true,
      "renowned_count": 0,
      "rug_ratio": 0,
      "score": 0.536837,
      "sells": 7491,
      "smart_degen_count": 1,
      "sniper_count": 8,
      "source_url": "https://gmgn.ai/sol/token/3Ky4tHxpiaFrSwE3uM9Am4zTBCHf8rRU1LSrrp32pump"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `tokens[].address` | The contract address of the trending token on the specified chain. |
| `tokens[].price` | Current trading price of the token in USD. |
| `tokens[].price_change_percent_1h` | The percentage change in token price over the past one hour. |
| `tokens[].volume` | Total trading volume in USD across the specified period. |
| `tokens[].swaps` | Total count of swap transactions executed within the evaluated timeframe. |
| `tokens[].liquidity` | Total current pool liquidity available for the token denominated in USD. |
| `tokens[].market_cap` | Current circulating market capitalization in USD. |
| `tokens[].sniper_count` | Number of identified sniper wallets that purchased the token near launch. |
| `tokens[].renounced_mint` | Boolean flag indicating whether the token contract's mint authority has been renounced. |
| `tokens[].top_10_holder_rate` | Proportion of total supply held by the top 10 token holders, expressed as a decimal ratio. |

### Notes

- Valid values for `chain` include sol, eth, base, bsc, tron, and monad, defaulting to sol if omitted.
- Ranking timeframes can be configured using `period` (such as 1h) and sorted by metrics like swaps.
- Tokens discovered from `tokens[].address` can be inspected further using [gmgn/token-detail](token-detail.md) or tracked with [gmgn/token-candles](token-candles.md).
- Data comes from GMGN and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gmgn/trending-tokens.json`](../../../catalog/models/gmgn/trending-tokens.json) · Store page: https://www.sandbase.ai/model/gmgn/trending-tokens
