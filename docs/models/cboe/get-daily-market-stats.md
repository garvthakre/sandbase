# Cboe Daily Market Statistics API: pricing, parameters and code examples

`cboe/get-daily-market-stats` · data API · Cboe · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cboe.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cboe%2Fget-daily-market-stats#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Inspecting Cboe daily put/call ratios (total, index, equity, ETP, VIX, SPX) and options contract volume/open interest for a given trading date.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cboe%2Fget-daily-market-stats#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cboe%2Fget-daily-market-stats#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cboe/get-daily-market-stats", "date": "2026-12-11"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cboe/get-daily-market-stats', {'date': '2026-12-11'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cboe/get-daily-market-stats", {
  "date": "2026-12-11"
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
	result, err := c.Run(ctx, "cboe/get-daily-market-stats", sandbase.Params{
		"date": "2026-12-11",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cboe/get-daily-market-stats` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string | yes | US trading date in YYYY-MM-DD format (e.g. '2026-12-11'). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

The Cboe Get Daily Market Stats API returns aggregated daily US options market statistics for a specified trading date. It provides overall put/call ratios across market segments alongside call, put, and total trading volume and open interest broken down by individual product.

### Use cases

- Tracking daily market sentiment changes across total, equity, and index put/call ratios.
- Analyzing call versus put volume distribution for benchmark products like the VIX or DJX.
- Measuring open interest trends across specific options contracts on a target trading session.
- Auditing daily options activity records against published Cboe summary statistics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cboe/get-daily-market-stats" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"date": "2026-12-11"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | Yes | US trading date in YYYY-MM-DD format (e.g. '2026-12-11'). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "date": "2026-12-11",
  "products": [
    {
      "open_interest_call": 8043923,
      "open_interest_put": 4693882,
      "open_interest_total": 12737805,
      "product": "CBOE VOLATILITY INDEX (VIX)",
      "volume_call": 691326,
      "volume_put": 396433,
      "volume_total": 1087759
    }
  ],
  "ratios": [
    {
      "name": "TOTAL PUT/CALL RATIO",
      "value": 0.91
    }
  ],
  "source_url": "https://cdn.cboe.com/data/us/options/market_statistics/daily/2026-12-11_daily_options"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `date` | The US trading date for the reported market statistics in YYYY-MM-DD format. |
| `products[].product` | The name or symbol of the underlying product or index. |
| `products[].volume_call` | The total number of call option contracts traded on the given date for this product. |
| `products[].volume_put` | The total number of put option contracts traded on the given date for this product. |
| `products[].volume_total` | The sum of call and put option contract volumes traded on the given date for this product. |
| `products[].open_interest_call` | The number of active, unsettled call option contracts open for this product. |
| `products[].open_interest_put` | The number of active, unsettled put option contracts open for this product. |
| `products[].open_interest_total` | The total count of all open call and put option contracts for this product. |
| `ratios[].name` | The market segment classification for the ratio, such as TOTAL PUT/CALL RATIO or INDEX PUT/CALL RATIO. |
| `ratios[].value` | The numeric put/call ratio calculation for the specified category. |

### Notes

- The `date` parameter must strictly match the YYYY-MM-DD pattern for valid US trading sessions.
- The response returns aggregated full-day snapshots rather than paginated or intraday time-series records.
- To find underlying option symbols included in these product aggregates, reference [cboe/search-options-symbols](search-options-symbols.md).
- To retrieve historical price levels for underlying indexes referenced in these stats, use [cboe/get-index-history](get-index-history.md).
- Data comes from Cboe and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cboe/get-daily-market-stats.json`](../../../catalog/models/cboe/get-daily-market-stats.json) · Store page: https://www.sandbase.ai/model/cboe/get-daily-market-stats
