# Coinglass Exchange Details API: pricing, parameters and code examples

`coinglass/get-exchange` · data API · Coinglass · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/coinglass.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=coinglass%2Fget-exchange#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Detail for an exchange name from list_exchanges or a coinglass.com/exchanges/<name> URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=coinglass%2Fget-exchange#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=coinglass%2Fget-exchange#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "coinglass/get-exchange", "exchange": "Binance"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('coinglass/get-exchange', {'exchange': 'Binance'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("coinglass/get-exchange", {
  "exchange": "Binance"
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
	result, err := c.Run(ctx, "coinglass/get-exchange", sandbase.Params{
		"exchange": "Binance",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/coinglass/get-exchange` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A coinglass.com/exchanges/<name> URL, alternative to `exchange`.  |
| `exchange` | string |  | Exchange display name as the site uses it (case-sensitive), e.g. `Binance`, `OKX`, `Bybit`. Pattern: ^[A-Za-z0-9. _-]{1,40}$.  |

## Details

Returns aggregate derivatives trading statistics for a single cryptocurrency exchange, including open interest, 24-hour trading volume, liquidations, and fee schedules. It requires either an exchange display name or a direct Coinglass exchange profile URL.

### Use cases

- Monitor total open interest and 24-hour liquidation totals across an individual exchange.
- Compare maker and taker fee percentages alongside total asset reserves across venues.
- Track 24-hour percentage changes in derivatives volume and open interest for market activity analysis.
- Retrieve options open interest and options 24-hour trading volume for supported derivatives platforms.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/coinglass/get-exchange" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"exchange": "Binance"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `exchange` | string | No | Exchange display name as the site uses it (case-sensitive), e.g. `Binance`, `OKX`, `Bybit`. Pattern: ^[A-Za-z0-9. _-]{1,40}$. |
| `url` | string | No | A coinglass.com/exchanges/<name> URL, alternative to `exchange`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "assets_usd": 107602707614.61,
  "exchange": "Binance",
  "liquidation_usd_24h": 129896771.03561082,
  "logo": "https://cdn.coinglasscdn.com/static/exchanges/270.png",
  "maker_fee_percent": 0.02,
  "observed_at_ms": 1798477702574,
  "oi_change_percent_24h": -3.13,
  "oi_volume_ratio": 0.5284,
  "open_interest_usd": 25032438885,
  "options_oi_usd": 1536863106.0153,
  "options_volume_usd_24h": 898689076.273604,
  "pairs": 868,
  "rank": null,
  "rating": "88",
  "site_link": "https://www.coinglass.com/goto/en_ex_binance_4",
  "taker_fee_percent": 0.05,
  "url": "https://www.coinglass.com/exchanges/Binance",
  "volume_change_percent_24h": 53.26,
  "volume_usd_24h": 47376855879
}
```

### Response fields

| Field | Meaning |
|---|---|
| `exchange` | Display name of the derivatives exchange. |
| `assets_usd` | Estimated total reserve assets held by the exchange in US dollars. |
| `open_interest_usd` | Current total open interest across all futures contracts on the exchange in US dollars. |
| `oi_change_percent_24h` | Percentage change in total open interest over the previous 24 hours. |
| `volume_usd_24h` | Total futures trading volume on the exchange over the previous 24 hours in US dollars. |
| `liquidation_usd_24h` | Total value of liquidated positions on the exchange over the last 24 hours in US dollars. |
| `maker_fee_percent` | Standard baseline maker fee expressed as a percentage. |
| `taker_fee_percent` | Standard baseline taker fee expressed as a percentage. |
| `observed_at_ms` | Unix timestamp in milliseconds when the snapshot data was recorded. |
| `pairs` | Total number of active trading pairs listed on the exchange. |

### Notes

- Pass either `exchange` (case-sensitive display name, such as `Binance` or `OKX`) or a full `url` string pointing to the exchange's Coinglass page.
- Valid exchange identifiers can be retrieved using [coinglass/list-exchanges](list-exchanges.md).
- Certain fields like `rank` can return `null` if ranking metrics are not populated for the requested exchange.
- Data comes from Coinglass and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/coinglass/get-exchange.json`](../../../catalog/models/coinglass/get-exchange.json) · Store page: https://www.sandbase.ai/model/coinglass/get-exchange
