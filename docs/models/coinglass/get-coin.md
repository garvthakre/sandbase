# Coinglass Coin Details API: pricing, parameters and code examples

`coinglass/get-coin` · data API · Coinglass · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/coinglass.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=coinglass%2Fget-coin#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Detail for a symbol returned by search_coins or list_coin_markets, or pasted from a coinglass.com/currencies/<symbol> URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=coinglass%2Fget-coin#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=coinglass%2Fget-coin#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "coinglass/get-coin", "symbol": "BTC"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('coinglass/get-coin', {'symbol': 'BTC'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("coinglass/get-coin", {
  "symbol": "BTC"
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
	result, err := c.Run(ctx, "coinglass/get-coin", sandbase.Params{
		"symbol": "BTC",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/coinglass/get-coin` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A coinglass.com coin page URL (`/currencies/<symbol>`, `/FundingRate/<symbol>`, `/liquidations/<symbol>`, `/open-interest/<symbol>`), alternative to `symbol`.  |
| `symbol` | string |  | Coin ticker as the site uses it, e.g. `BTC`. Case-insensitive; upper-cased before the request. Pattern: ^[A-Za-z0-9._-]{1,20}$.  |

## Details

The Coinglass Get Coin endpoint returns a comprehensive profile and market summary for a specific cryptocurrency, including spot and futures metrics, open interest, and project links. It requires either a valid coin ticker symbol or a supported Coinglass page URL.

### Use cases

- Displaying high-level market metrics and derivatives statistics on a cryptocurrency profile page.
- Monitoring 24-hour liquidation volume and liquidation event counts for a specific asset.
- Analyzing trader positioning using long/short ratios alongside Binance and OKX account ratios.
- Extracting official external resource links such as block explorers, documentation, and source code repositories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/coinglass/get-coin" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "BTC"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `symbol` | string | No | Coin ticker as the site uses it, e.g. `BTC`. Case-insensitive; upper-cased before the request. Pattern: ^[A-Za-z0-9._-]{1,20}$. |
| `url` | string | No | A coinglass.com coin page URL (`/currencies/<symbol>`, `/FundingRate/<symbol>`, `/liquidations/<symbol>`, `/open-interest/<symbol>`), alternative to `symbol`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "circulating_supply": 20131314.79155096,
  "futures_volume_usd_24h": 60823797258.3507,
  "has_futures": true,
  "has_spot": true,
  "instrument": {
    "base_asset": "BTC",
    "exchange": "Binance",
    "instrument_id": "BTCUSDT",
    "quote_asset": "USDT"
  },
  "links": {
    "chats": [],
    "explorers": [
      "https://blockchain.info/"
    ],
    "message_boards": [
      "https://bitcointalk.org"
    ],
    "reddits": [
      "https://reddit.com/r/bitcoin"
    ],
    "source_code": [
      "https://github.com/bitcoin/bitcoin"
    ],
    "technical_docs": [
      "https://bitcoin.org/bitcoin.pdf"
    ],
    "twitters": [],
    "websites": [
      "https://bitcoin.org/"
    ]
  },
  "liquidation_count_24h": 13425,
  "liquidation_usd_24h": 142028541.52517143,
  "logo": "https://cdn.coinglasscdn.com/static/img/coins/bitcoin-BTC.png",
  "market": {
    "binance_global_account_ratio": 1.7548,
    "binance_top_account_ratio": 1.9568,
    "binance_top_position_ratio": 1.8756,
    "futures_oi_change_percent_24h": -4.57,
    "futures_oi_usd": 35222714605.5568,
    "futures_volume_change_percent_24h": 58,
    "futures_volume_usd_24h": 60809489363.6988,
    "long_short_ratio_24h": 0.9916,
    "okx_global_account_ratio": 1.83,
    "options_oi_change_percent_24h": 3.02,
    "options_oi_usd": 21949560676.77358,
    "options_volume_change_percent_24h": 79.94,
    "options_volume_usd_24h": 2971853562.1911516
  },
  "market_cap_usd": 978146475522.1678,
  "max_supply": 21000000,
  "name": "Bitcoin",
  "observed_at_ms": 1798477701956,
  "open_interest_usd": 35226155069.3433,
  "price": 48576.2,
  "price_change_percent_24h": -2.7,
  "price_change_percent_7d": 7.54,
  "spot_volume_usd_24h": 4517412438.224,
  "symbol": "BTC",
  "tags": [
    "layer-1"
  ],
  "total_supply": 20131314.79155096,
  "url": "https://www.coinglass.com/currencies/BTC"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `symbol` | The normalized ticker symbol identifying the cryptocurrency, such as BTC. |
| `price` | Current trading price of the asset expressed in USD. |
| `market_cap_usd` | Total market capitalization of the circulating supply expressed in USD. |
| `open_interest_usd` | Aggregated open interest across tracked derivatives markets denominated in USD. |
| `liquidation_usd_24h` | Total dollar value of positions liquidated over the preceding 24 hours. |
| `liquidation_count_24h` | Total count of individual liquidation occurrences recorded over the preceding 24 hours. |
| `market.long_short_ratio_24h` | The overall 24-hour ratio of long positions relative to short positions. |
| `market.binance_top_account_ratio` | The ratio of net long to short positions held by top-tier Binance accounts. |
| `instrument.instrument_id` | Identifier of the primary tracked reference market instrument, such as BTCUSDT. |
| `observed_at_ms` | Unix timestamp in milliseconds marking when the market snapshot was taken. |

### Notes

- Queries accept either a `symbol` matching `^[A-Za-z0-9._-]{1,20}$` (automatically converted to uppercase) or a Coinglass URL via `url`.
- If identifying symbols dynamically, use [coinglass/search-coins](search-coins.md) to look up valid tickers first.
- For granular order books and exchange-level listings for the symbol, refer to [coinglass/list-coin-markets](list-coin-markets.md).
- Data comes from Coinglass and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/coinglass/get-coin.json`](../../../catalog/models/coinglass/get-coin.json) · Store page: https://www.sandbase.ai/model/coinglass/get-coin
