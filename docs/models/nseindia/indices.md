# NSE India Indices API: pricing, parameters and code examples

`nseindia/indices` · data API · NSE India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nse-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nseindia%2Findices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover index names for `index_constituents`, or get the market overview in one call.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nseindia%2Findices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nseindia%2Findices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nseindia/indices"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nseindia/indices', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nseindia/indices", {});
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
	result, err := c.Run(ctx, "nseindia/indices", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nseindia/indices` with the body above minus `model`.

## Details

This API returns a snapshot of major National Stock Exchange of India (NSE) indices, including their current levels, day ranges, 52-week ranges, and percentage changes. It takes no request parameters and provides a market-wide overview across headline benchmarks.

### Use cases

- Displaying a real-time market overview dashboard for Indian headline indices like NIFTY 50 and NIFTY BANK.
- Discovering valid index names to fetch constituent equity lists via [nseindia/index-constituents](index-constituents.md).
- Screening index performance across daily percent changes and proximity to 52-week highs or lows.
- Recording end-of-day index closing figures and high-low ranges for historical tracking.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nseindia/indices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 15,
  "country": "IN",
  "exchange": "NSE",
  "indices": [
    {
      "has_constituents": true,
      "high": 25390.65,
      "index": "NIFTY 50",
      "last": 25390.65,
      "low": 25163.55,
      "open": 25280.8,
      "percent_change": 0.44,
      "previous_close": 25280.4,
      "time": "28-Dec-2026 15:40",
      "year_high": 26373.2,
      "year_low": 22179.9
    }
  ],
  "observed_at_ms": 1798474537234,
  "source_url": "https://www.nseindia.com/api/NextApi/apiClient?functionName=getIndexData&type=All"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of indices returned in the response list. |
| `indices[].index` | Name of the index, such as 'NIFTY 50' or 'NIFTY BANK'. |
| `indices[].last` | Latest observed index price level. |
| `indices[].percent_change` | Percentage change of the index level relative to the previous close. |
| `indices[].open` | Opening price level of the index for the trading session. |
| `indices[].high` | Highest price level reached by the index during the trading session. |
| `indices[].low` | Lowest price level reached by the index during the trading session. |
| `indices[].year_high` | 52-week high price level for the index. |
| `indices[].has_constituents` | Boolean flag indicating whether constituent stock data is available for this index. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the data snapshot was captured. |

### Notes

- The endpoint takes no query parameters and returns all tracked headline indices in a single payload.
- Indices with `has_constituents: true` can be queried in [nseindia/index-constituents](index-constituents.md) using their exact `index` string.
- Timestamps in `indices[].time` are formatted as 'DD-Mon-YYYY HH:mm' in Indian Standard Time (IST).
- Data comes from NSE India and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nseindia/indices.json`](../../../catalog/models/nseindia/indices.json) · Store page: https://www.sandbase.ai/model/nseindia/indices
