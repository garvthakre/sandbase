# Coinglass Search Coins API: pricing, parameters and code examples

`coinglass/search-coins` · data API · Coinglass · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/coinglass.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=coinglass%2Fsearch-coins#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a coin name or ticker to the `symbol` the other functions take.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=coinglass%2Fsearch-coins#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=coinglass%2Fsearch-coins#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "coinglass/search-coins", "keyword": "eth"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('coinglass/search-coins', {'keyword': 'eth'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("coinglass/search-coins", {
  "keyword": "eth"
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
	result, err := c.Run(ctx, "coinglass/search-coins", sandbase.Params{
		"keyword": "eth",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/coinglass/search-coins` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `keyword` | string | yes | Symbol or name fragment, e.g. `eth`, `bitcoin`.  |

## Details

This API searches for cryptocurrencies on Coinglass matching a query string. It takes a single keyword representing a full or partial coin name or ticker symbol and returns matching assets with prices, market cap, 24-hour trading volumes, and default tracking instruments. Use it to resolve search terms into normalized symbols needed by other endpoints.

### Use cases

- Look up canonical coin symbols from user-entered text to pass into [coinglass/get-coin](get-coin.md).
- Power an auto-complete search bar for crypto assets in a dashboard.
- Retrieve baseline 24-hour spot and futures trading volumes alongside current prices for a specific asset.
- Identify the primary trading exchange and instrument pair tracked by Coinglass for a given token.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/coinglass/search-coins" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "eth"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | Symbol or name fragment, e.g. `eth`, `bitcoin`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 6,
  "keyword": "eth",
  "observed_at_ms": 1798474656215,
  "results": [
    {
      "circulating_supply": 122343908.08498047,
      "futures_volume_usd_24h": 27810588729.3809,
      "instrument": {
        "base_asset": "ETH",
        "exchange": "Binance",
        "instrument_id": "ETHUSDT",
        "quote_asset": "USDT"
      },
      "liquidation_usd_24h": 0,
      "logo": "https://cdn.coinglasscdn.com/static/img/coins/ethereum-ETH.png",
      "market_cap_usd": 188121205667.73886,
      "market_type": "perp",
      "name": "Ethereum",
      "price": 1539.03,
      "price_change_percent_24h": -3.74,
      "spot_volume_usd_24h": 1453841216.3401,
      "symbol": "ETH",
      "url": "https://www.coinglass.com/currencies/ETH"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of coin search results returned in the response. |
| `results[].symbol` | The canonical ticker symbol for the coin (for example, ETH or WBETH). |
| `results[].name` | The full display name of the cryptocurrency asset. |
| `results[].price` | Current price of the asset in USD. |
| `results[].market_cap_usd` | Total market capitalization of the asset denominated in USD. |
| `results[].futures_volume_usd_24h` | Total 24-hour futures trading volume across tracked markets in USD. |
| `results[].spot_volume_usd_24h` | Total 24-hour spot trading volume across tracked markets in USD. |
| `results[].instrument.exchange` | The exchange hosting the primary instrument tracked for this coin. |
| `results[].instrument.instrument_id` | The exchange-specific trading pair identifier (for example, ETHUSDT). |
| `results[].market_type` | The market contract type for the primary tracked instrument, such as perp or spot. |

### Notes

- Keywords can match either the token symbol or the token display name.
- If no coins match the provided keyword, `results` returns an empty array and `count` is 0.
- Use the returned `results[].symbol` value when querying endpoints like [coinglass/list-coin-markets](list-coin-markets.md) or [coinglass/funding-rate-history](funding-rate-history.md).
- Data comes from Coinglass and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/coinglass/search-coins.json`](../../../catalog/models/coinglass/search-coins.json) · Store page: https://www.sandbase.ai/model/coinglass/search-coins
