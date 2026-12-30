# Aistockmap Get Price History API: pricing, parameters and code examples

`aistockmap/get-price-history` · data API · Aistockmap · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/aistockmap.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aistockmap%2Fget-price-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use for quote dates and prices over time.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aistockmap%2Fget-price-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aistockmap%2Fget-price-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aistockmap/get-price-history", "code": "2330"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aistockmap/get-price-history', {'code': '2330'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aistockmap/get-price-history", {
  "code": "2330"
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
	result, err := c.Run(ctx, "aistockmap/get-price-history", sandbase.Params{
		"code": "2330",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aistockmap/get-price-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `code` | string | yes | Stock code as Aistockmap uses it: TW 4-6 digit code (2330, 00400A), US ticker (NVDA), JP {code}.JP, KR {code}.KS. Case-insensitive; normalized to upper case. Pattern: ^[A-Za-z0-9][A-Za-z0-9.\-]{0,11}$.  |
| `range` | string |  | Range.  |
| `interval` | string |  | Interval.  |

## Details

This API returns historical open, high, low, close, and volume (OHLCV) price bars and dividend events for a single security or market index. It requires a stock code and accepts optional interval and range parameters to define the time window. Data is returned as a sequential array of price bars with volume metrics.

### Use cases

- Rendering historical candlestick or line charts across customizable date ranges.
- Tracking benchmark performance over time by querying the TAIEX index using code TWII.
- Analyzing historical trading volume spikes relative to price movements.
- Auditing dividend distributions that occurred within a specific historical window.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aistockmap/get-price-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code": "2330"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code` | string | Yes | Stock code as Aistockmap uses it: TW 4-6 digit code (2330, 00400A), US ticker (NVDA), JP {code}.JP, KR {code}.KS. Case-insensitive; normalized to upper case. Pattern: ^[A-Za-z0-9][A-Za-z0-9.\-]{0,11}$. |
| `interval` | string | No | Interval. |
| `range` | string | No | Range. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bars": [
    {
      "close": 2475,
      "date": "2026-09-29T01:00:00.000Z",
      "high": 2495,
      "low": 2475,
      "open": 2475,
      "volume": 26893348
    }
  ],
  "code": "2330",
  "count": 61,
  "dividends": [],
  "interval": "1d",
  "observed_at_ms": 1798474690692,
  "range": "3mo",
  "url": "https://aistockmap.com/api/stock-history/2330?interval=1d&range=3mo"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code` | The normalized stock ticker or market index symbol. |
| `count` | The total number of price bar records returned in the response. |
| `interval` | The time duration represented by each price bar, such as 1d. |
| `range` | The total time window queried, such as 3mo. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the data was generated. |
| `bars[]` | Array of sequential historical OHLCV price and volume observations. |
| `bars[].date` | The start timestamp of the price bar in ISO 8601 UTC format. |
| `bars[].open` | The opening price for the interval. |
| `bars[].high` | The highest price reached during the interval. |
| `bars[].low` | The lowest price reached during the interval. |

### Notes

- The code parameter is case-insensitive and normalized to uppercase; it accepts Taiwan numeric codes (e.g., 2330), US symbols (e.g., NVDA), regional suffixes (.JP, .KS), or TWII for the TAIEX index.
- Querying an unrecognized or unlisted symbol results in a not_found response.
- For current price snapshots rather than historical intervals, use [aistockmap/get-quotes](get-quotes.md).
- Data comes from Aistockmap and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aistockmap/get-price-history.json`](../../../catalog/models/aistockmap/get-price-history.json) · Store page: https://www.sandbase.ai/model/aistockmap/get-price-history
