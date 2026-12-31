# Crypto Market Global Metrics API: pricing, parameters and code examples

`crypto-market/global-metrics` · data API · Crypto Market · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/crypto-market.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=crypto-market%2Fglobal-metrics#inspect)

**Price:** $0.002396 per run in this example (actual price may vary) · **Modes:** sync

Get aggregate cryptocurrency market statistics, including total market capitalization, 24-hour trading volume, asset dominance percentages, and sector-level metrics. Requires no input parameters.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.002396 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.002396)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=crypto-market%2Fglobal-metrics#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=crypto-market%2Fglobal-metrics#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "crypto-market/global-metrics"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('crypto-market/global-metrics', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("crypto-market/global-metrics", {});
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
	result, err := c.Run(ctx, "crypto-market/global-metrics", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/crypto-market/global-metrics` with the body above minus `model`.

## Details

This endpoint returns high-level metrics for the global cryptocurrency market in a single payload. It provides figures for total market capitalization, aggregate volume, Bitcoin and Ethereum dominance, and sector statistics for DeFi, stablecoins, and derivatives. No request parameters are required.

### Use cases

- Display overall cryptocurrency market capitalization and 24-hour volume on a financial dashboard.
- Track shifts in Bitcoin and Ethereum market dominance percentages over time.
- Monitor trading activity and market capitalization within decentralized finance and stablecoin sectors.
- Audit the count of active tokens, trading pairs, and exchanges across the market.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/crypto-market/global-metrics" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "global_metrics",
  "platform": "crypto_market",
  "results": {
    "active_exchange_count": 991,
    "active_pair_count": 101961,
    "active_token_count": 7620,
    "altcoin_market_cap_usd": 803163329372.0739,
    "altcoin_volume_24h_usd": 17778796656.06474,
    "btc_dominance_change_24h": 0.123772068962,
    "btc_dominance_pct": 55.677739248962,
    "collected_at": "2026-12-27T18:13:25+00:00",
    "defi_change_24h_pct": -15.162307267609,
    "defi_market_cap_usd": 58487899081.10674,
    "defi_volume_24h_usd": 4330439734.056341,
    "derivatives_change_24h_pct": -7.610463125896,
    "derivatives_volume_24h_usd": 318643012743.6618,
    "eth_dominance_change_24h": 0.052925227152,
    "eth_dominance_pct": 10.846044747152,
    "platform": "crypto_market",
    "stablecoin_change_24h_pct": -21.735966040059,
    "stablecoin_market_cap_usd": 263747052481.57962,
    "stablecoin_volume_24h_usd": 31548354513.9156,
    "total_market_cap_usd": 1812099192962.009,
    "total_token_count": 40429,
    "total_volume_24h_usd": 31646517998.01,
    "updated_at": "2026-12-27T18:08:59+00:00"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results.total_market_cap_usd` | The total market capitalization of all tracked cryptocurrencies in US dollars. |
| `results.total_volume_24h_usd` | The aggregate 24-hour trading volume across all tracked markets in US dollars. |
| `results.btc_dominance_pct` | The percentage of total cryptocurrency market capitalization held by Bitcoin. |
| `results.eth_dominance_pct` | The percentage of total cryptocurrency market capitalization held by Ethereum. |
| `results.defi_market_cap_usd` | The combined market capitalization of decentralized finance tokens in US dollars. |
| `results.stablecoin_market_cap_usd` | The total market capitalization of all tracked stablecoins in US dollars. |
| `results.derivatives_volume_24h_usd` | The aggregate 24-hour trading volume for cryptocurrency derivative contracts in US dollars. |
| `results.active_token_count` | The number of distinct tokens actively traded across tracked platforms. |

### Notes

- No request parameters are accepted or required.
- All financial values are calculated and presented in USD.
- Timestamps use ISO 8601 formatting with UTC timezone offsets.

### Pricing

$0.002396 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/crypto-market/global-metrics.json`](../../../catalog/models/crypto-market/global-metrics.json) · Store page: https://www.sandbase.ai/model/crypto-market/global-metrics
