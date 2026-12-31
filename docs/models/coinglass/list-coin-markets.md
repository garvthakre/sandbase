# Coinglass Coin Market Rankings API: pricing, parameters and code examples

`coinglass/list-coin-markets` · data API · Coinglass · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/coinglass.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=coinglass%2Flist-coin-markets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Rank or screen coins by any market metric, or page through the whole universe.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=coinglass%2Flist-coin-markets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=coinglass%2Flist-coin-markets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "coinglass/list-coin-markets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('coinglass/list-coin-markets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("coinglass/list-coin-markets", {});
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
	result, err := c.Run(ctx, "coinglass/list-coin-markets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/coinglass/list-coin-markets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `sort` | string |  | Row field to sort by as the site names it, e.g. `h4PriceChangePercent`, `h1LiquidationUsd`, `h4OiChangePercent`, `rsi4h`, `openInterest`, `volUsd`, `marketCap`. Empty for the site's default order (market cap). Pattern:…  |
| `order` | string |  | Sort direction; default `desc` when `sort` is set.  |
| `keyword` | string |  | Server-side symbol/name filter.  |
| `exchange` | string |  | Exchange display name to scope open interest and volume to (e.g. `Binance`); default `all`. Pattern: ^[A-Za-z0-9. _-]{1,40}$.  |
| `page_size` | number |  | Page size.  |

## Details

This API returns a list of cryptocurrency markets with spot prices, market capitalization, derivatives open interest, 24-hour trading volume, liquidations, funding rates, and RSI indicators. It accepts optional parameters for filtering by coin keyword or exchange name, sorting by metrics like price change or open interest, and paginating results. An empty request returns coins ordered by market capitalization across all exchanges.

### Use cases

- Screening crypto assets by multi-timeframe price or open interest percentage changes.
- Identifying coins with overbought or oversold RSI levels across 1-hour, 4-hour, and 1-day timeframes.
- Ranking tokens by 24-hour total liquidation volume and long/short positioning ratios.
- Building market overview tables that page through the entire universe of derivatives-tracked assets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/coinglass/list-coin-markets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `exchange` | string | No | Exchange display name to scope open interest and volume to (e.g. `Binance`); default `all`. Pattern: ^[A-Za-z0-9. _-]{1,40}$. |
| `keyword` | string | No | Server-side symbol/name filter. |
| `order` | string | No | Sort direction; default `desc` when `sort` is set. |
| `page` | number | No | Page. |
| `page_size` | number | No | Page size. |
| `sort` | string | No | Row field to sort by as the site names it, e.g. `h4PriceChangePercent`, `h1LiquidationUsd`, `h4OiChangePercent`, `rsi4h`, `openInterest`, `volUsd`, `marketCap`. Empty for the site's default order (market cap). Pattern: ^[A-Za-z0-9]{0,40}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "exchange": "all",
  "next_page": 2,
  "observed_at_ms": 1798474652267,
  "order": null,
  "page": 1,
  "page_size": 20,
  "rows": [
    {
      "avg_funding_rate_by_oi": 0.004405,
      "avg_funding_rate_by_volume": 0.003206,
      "liquidation_usd_1h": 4393152.72844432,
      "liquidation_usd_24h": 140067427.7637615,
      "liquidation_usd_4h": 17187499.03809646,
      "logo": "https://cdn.coinglasscdn.com/static/img/coins/bitcoin-BTC.png",
      "long_liquidation_usd_24h": 105580242.47902276,
      "long_short_ratio_24h": 0.9928,
      "market_cap_usd": 975816528094.6846,
      "name": "Bitcoin",
      "oi_change_percent_1h": -0.17,
      "oi_change_percent_24h": -4.43,
      "oi_change_percent_4h": -0.53,
      "oi_market_cap_ratio": 0.0361,
      "oi_volume_ratio": 0.5876,
      "open_interest_amount": 726665.9185,
      "open_interest_usd": 35220064279.3832,
      "price": 48459.9,
      "price_change_percent_1h": -0.1,
      "price_change_percent_24h": -3,
      "price_change_percent_4h": 0.65,
      "price_change_percent_7d": 7.3,
      "rsi_1d": 45.36,
      "rsi_1h": 42.1,
      "rsi_4h": 47.2,
      "short_liquidation_usd_24h": 34487185.28473873,
      "symbol": "BTC",
      "url": "https://www.coinglass.com/currencies/BTC",
      "volume_change_percent_24h": 56.35,
      "volume_usd_24h": 59940526585.5229
    }
  ],
  "sort": null,
  "total": 989
}
```

### Response fields

| Field | Meaning |
|---|---|
| `rows[].symbol` | Cryptocurrency ticker symbol, such as BTC or ETH. |
| `rows[].price` | Current coin price in USD. |
| `rows[].market_cap_usd` | Total market capitalization in USD. |
| `rows[].open_interest_usd` | Total futures open interest aggregated across tracked exchanges in USD. |
| `rows[].avg_funding_rate_by_oi` | Average perpetual contract funding rate weighted by open interest. |
| `rows[].liquidation_usd_24h` | Total liquidations over the trailing 24 hours in USD. |
| `rows[].long_short_ratio_24h` | Ratio of long accounts to short accounts over the trailing 24 hours. |
| `rows[].rsi_4h` | Relative Strength Index value computed on a 4-hour interval. |
| `total` | Total count of coins matching the current query filter. |
| `next_page` | Page number for the next page of results, or null if at the end. |

### Notes

- Pagination is controlled using the `page` and `page_size` parameters, and `next_page` displays the index of the subsequent batch.
- Sort ordering is applied by setting `sort` to metric keys such as `h4PriceChangePercent`, `marketCap`, or `openInterest`, combined with `order` set to `asc` or `desc`.
- To inspect detailed history for an individual token discovered in this table, query [coinglass/get-coin](get-coin.md) or [coinglass/open-interest-history](open-interest-history.md).
- Data comes from Coinglass and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/coinglass/list-coin-markets.json`](../../../catalog/models/coinglass/list-coin-markets.json) · Store page: https://www.sandbase.ai/model/coinglass/list-coin-markets
