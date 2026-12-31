# Coinglass Exchange Directory API: pricing, parameters and code examples

`coinglass/list-exchanges` · data API · Coinglass · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/coinglass.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=coinglass%2Flist-exchanges#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover exchange names for other functions or compare exchanges.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=coinglass%2Flist-exchanges#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=coinglass%2Flist-exchanges#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "coinglass/list-exchanges"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('coinglass/list-exchanges', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("coinglass/list-exchanges", {});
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
	result, err := c.Run(ctx, "coinglass/list-exchanges", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/coinglass/list-exchanges` with the body above minus `model`.

## Details

This API returns a ranked list of tracked crypto derivatives exchanges along with market metrics such as open interest, 24-hour trading volumes, liquidations, and fee schedules. It requires no request parameters and returns all currently tracked exchanges in a single response.

### Use cases

- Look up valid exchange identifiers to use as inputs for exchange-specific endpoints like [coinglass/get-exchange](get-exchange.md).
- Rank crypto futures exchanges by open interest or 24-hour trading volume.
- Compare maker and taker fee percentages across different trading platforms.
- Monitor 24-hour liquidation totals and open interest changes across global derivatives markets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/coinglass/list-exchanges" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 22,
  "exchanges": [
    {
      "assets_usd": null,
      "exchange": "Binance",
      "liquidation_usd_24h": 127464634.46376915,
      "logo": "https://cdn.coinglasscdn.com/static/exchanges/270.png",
      "maker_fee_percent": 0.02,
      "oi_change_percent_24h": -3.28,
      "oi_volume_ratio": 0.5393,
      "open_interest_usd": 25026163739,
      "options_oi_usd": 1521785222.0665998,
      "options_volume_usd_24h": 872563969.9443213,
      "pairs": 868,
      "rank": 1,
      "rating": "88",
      "site_link": "https://www.coinglass.com/goto/en_ex_binance_4",
      "taker_fee_percent": 0.05,
      "url": "https://www.coinglass.com/exchanges/Binance",
      "volume_change_percent_24h": 52.38,
      "volume_usd_24h": 46404312950
    }
  ],
  "observed_at_ms": 1798474654020
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of tracked exchanges returned in the list. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the exchange ranking snapshot was recorded. |
| `exchanges[].rank` | The ordinal ranking position of the exchange based on overall market metrics. |
| `exchanges[].exchange` | The name of the exchange platform. |
| `exchanges[].open_interest_usd` | Total open interest held on the exchange denominated in USD. |
| `exchanges[].volume_usd_24h` | Total trading volume across all derivatives pairs on the exchange over the past 24 hours, in USD. |
| `exchanges[].liquidation_usd_24h` | Total value of liquidated positions on the exchange over the past 24 hours, in USD. |
| `exchanges[].oi_volume_ratio` | The ratio of total open interest to 24-hour trading volume. |
| `exchanges[].maker_fee_percent` | Base maker trading fee expressed as a percentage. |
| `exchanges[].taker_fee_percent` | Base taker trading fee expressed as a percentage. |

### Notes

- The request takes an empty JSON object `{}` and accepts no query parameters or pagination settings.
- Certain fields like `assets_usd` may return `null` if reserve data is not available for that exchange.
- Use the exact string from `exchanges[].exchange` when querying exchange-scoped endpoints such as [coinglass/get-exchange](get-exchange.md) or [coinglass/open-interest-history](open-interest-history.md).
- Data comes from Coinglass and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/coinglass/list-exchanges.json`](../../../catalog/models/coinglass/list-exchanges.json) · Store page: https://www.sandbase.ai/model/coinglass/list-exchanges
