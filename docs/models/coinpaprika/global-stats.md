# CoinPaprika Global Stats API: pricing, parameters and code examples

`coinpaprika/global-stats` · data API · CoinPaprika · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/coinpaprika.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=coinpaprika%2Fglobal-stats#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking overall crypto market capitalization, 24h volume, and BTC dominance.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=coinpaprika%2Fglobal-stats#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=coinpaprika%2Fglobal-stats#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "coinpaprika/global-stats"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('coinpaprika/global-stats', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("coinpaprika/global-stats", {});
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
	result, err := c.Run(ctx, "coinpaprika/global-stats", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/coinpaprika/global-stats` with the body above minus `model`.

## Details

This endpoint returns high-level aggregate statistics for the entire cryptocurrency market, including total market capitalization, 24-hour trading volume, Bitcoin dominance, and all-time high benchmarks. It does not take any request parameters or filters.

### Use cases

- Displaying macro market overview metrics in dashboard header banners.
- Tracking Bitcoin dominance trends relative to the wider altcoin market.
- Monitoring 24-hour percentage changes in total market capitalization and trading volume.
- Benchmarking current crypto market size against historical all-time high valuations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/coinpaprika/global-stats" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bitcoin_dominance_percentage": 52.7,
  "cryptocurrencies_number": 11998,
  "last_updated": 1798474596,
  "market_cap_ath_date": "2025-10-05T10:10:00Z",
  "market_cap_ath_value": 4823580636226,
  "market_cap_change_24h": -2.61,
  "market_cap_usd": 1851395615811,
  "observed_at_ms": 1798474770462,
  "source_url": "https://api.coinpaprika.com/v1/global",
  "volume_24h_ath_date": "2022-03-26T03:05:00Z",
  "volume_24h_ath_value": 2461621335224,
  "volume_24h_change_24h": 65.68,
  "volume_24h_usd": 53536063475
}
```

### Response fields

| Field | Meaning |
|---|---|
| `market_cap_usd` | Total market capitalization of all tracked cryptocurrencies denominated in US dollars. |
| `market_cap_change_24h` | Percentage change in total market capitalization over the last 24 hours. |
| `volume_24h_usd` | Total trading volume across all tracked cryptocurrencies over the last 24 hours in US dollars. |
| `volume_24h_change_24h` | Percentage change in total 24-hour trading volume compared to the previous 24-hour period. |
| `bitcoin_dominance_percentage` | Bitcoin's share of total cryptocurrency market capitalization expressed as a percentage. |
| `cryptocurrencies_number` | Total count of active cryptocurrencies tracked in the dataset. |
| `market_cap_ath_value` | Highest recorded total market capitalization in US dollars. |
| `market_cap_ath_date` | ISO 8601 UTC timestamp recording when the all-time high market capitalization was reached. |
| `last_updated` | Unix timestamp in seconds representing when the market data was calculated. |

### Notes

- This endpoint accepts an empty request and does not support query parameters or pagination.
- All valuation metrics (`market_cap_usd`, `volume_24h_usd`, and ATH values) are returned strictly in USD.
- For metrics on individual coins rather than global aggregates, use [coinpaprika/coin-ticker](coin-ticker.md) or [coinpaprika/coin-detail](coin-detail.md).
- Data comes from CoinPaprika and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/coinpaprika/global-stats.json`](../../../catalog/models/coinpaprika/global-stats.json) · Store page: https://www.sandbase.ai/model/coinpaprika/global-stats
