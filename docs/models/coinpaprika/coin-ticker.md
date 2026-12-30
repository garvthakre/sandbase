# CoinPaprika Coin Ticker API: pricing, parameters and code examples

`coinpaprika/coin-ticker` · data API · CoinPaprika · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/coinpaprika.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=coinpaprika%2Fcoin-ticker#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Fetching real-time USD pricing and market metrics for a specific cryptocurrency.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=coinpaprika%2Fcoin-ticker#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=coinpaprika%2Fcoin-ticker#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "coinpaprika/coin-ticker", "coin_id": "btc-bitcoin"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('coinpaprika/coin-ticker', {'coin_id': 'btc-bitcoin'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("coinpaprika/coin-ticker", {
  "coin_id": "btc-bitcoin"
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
	result, err := c.Run(ctx, "coinpaprika/coin-ticker", sandbase.Params{
		"coin_id": "btc-bitcoin",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/coinpaprika/coin-ticker` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `coin_id` | string | yes | CoinPaprika coin identifier (e.g. 'btc-bitcoin', 'eth-ethereum').  |

## Details

This API returns real-time USD pricing, trading volume, market capitalization, circulating supply, and historical percentage changes for a single cryptocurrency. It requires a CoinPaprika coin identifier string, such as 'btc-bitcoin'.

### Use cases

- Displaying current cryptocurrency prices, market cap, and rankings on a financial dashboard.
- Monitoring 1-hour, 24-hour, and 7-day price percentage movements to trigger trade or alert systems.
- Evaluating an asset's current valuation against its historical all-time high price and date.
- Auditing circulating and maximum token supply figures for market analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/coinpaprika/coin-ticker" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"coin_id": "btc-bitcoin"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `coin_id` | string | Yes | CoinPaprika coin identifier (e.g. 'btc-bitcoin', 'eth-ethereum'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "ath_date": "2025-10-06T19:00:40Z",
  "ath_price_usd": 126173.1777846797,
  "beta_value": 1.12232,
  "first_data_at": "2010-07-17T00:00:00Z",
  "id": "btc-bitcoin",
  "last_updated": "2026-12-28T16:17:06Z",
  "market_cap_usd": 975122700835,
  "max_supply": 21000000,
  "name": "Bitcoin",
  "observed_at_ms": 1798474770567,
  "percent_change_1h": -0.3100000023841858,
  "percent_change_24h": -2.9200000762939453,
  "percent_change_30d": -19.100000381469727,
  "percent_change_7d": 7.5,
  "percent_from_price_ath": -61.6,
  "price_usd": 48454.76818829071,
  "rank": 1,
  "source_url": "https://api.coinpaprika.com/v1/tickers/btc-bitcoin",
  "symbol": "BTC",
  "total_supply": 20124391,
  "volume_24h_usd": 10885849653.63304
}
```

### Response fields

| Field | Meaning |
|---|---|
| `price_usd` | Current trading price of the asset expressed in US dollars. |
| `market_cap_usd` | Total market capitalization in US dollars, calculated from circulating supply and current price. |
| `volume_24h_usd` | Total trading volume recorded over the trailing 24 hours in US dollars. |
| `percent_change_24h` | Price percentage change over the last 24 hours. |
| `percent_from_price_ath` | Percentage decrease from the asset's recorded all-time high price. |
| `ath_price_usd` | Highest recorded historical price for the asset in US dollars. |
| `ath_date` | ISO 8601 UTC timestamp indicating when the all-time high price occurred. |
| `rank` | Position of the asset sorted by total market capitalization. |
| `total_supply` | Total quantity of tokens currently in existence. |
| `last_updated` | ISO 8601 UTC timestamp indicating when the market data was last calculated. |

### Notes

- The `coin_id` parameter requires standard slug identifiers, which can be located using [coinpaprika/search-coins](search-coins.md).
- Timestamps such as `ath_date`, `first_data_at`, and `last_updated` are formatted in UTC as ISO 8601 strings.
- Values for `max_supply` represent theoretical hard caps and will not change for coins with fixed issuance models like Bitcoin.
- For static project details, descriptions, and contract addresses rather than ticker metrics, use [coinpaprika/coin-detail](coin-detail.md).
- Data comes from CoinPaprika and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/coinpaprika/coin-ticker.json`](../../../catalog/models/coinpaprika/coin-ticker.json) · Store page: https://www.sandbase.ai/model/coinpaprika/coin-ticker
