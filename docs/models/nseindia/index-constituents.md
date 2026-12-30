# NSE India Index Constituents API: pricing, parameters and code examples

`nseindia/index-constituents` · data API · NSE India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nse-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nseindia%2Findex-constituents#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

A whole index at once: NIFTY 50, NIFTY BANK, NIFTY IT, ...

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nseindia%2Findex-constituents#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nseindia%2Findex-constituents#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nseindia/index-constituents", "index": "NIFTY 50"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nseindia/index-constituents', {'index': 'NIFTY 50'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nseindia/index-constituents", {
  "index": "NIFTY 50"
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
	result, err := c.Run(ctx, "nseindia/index-constituents", sandbase.Params{
		"index": "NIFTY 50",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nseindia/index-constituents` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `index` | string | yes | NSE index name, e.g. `NIFTY 50` (case-insensitive), or the market-watch list `SECURITIES IN F&O` or `PERMITTED TO TRADE`.  |

## Details

This API returns live constituent quotes, advance and decline statistics, and overall index levels for a designated National Stock Exchange of India (NSE) index. It accepts a single index name or predefined market-watch list as input.

### Use cases

- Monitor intraday price movements and trading volumes across all members of the NIFTY 50 index.
- Track market breadth across an index using advance, decline, and unchanged counters.
- Inspect free-float market capitalization figures across sector-specific indices like NIFTY BANK or NIFTY IT.
- Retrieve trading metrics for broader watchlists such as all F&O securities or permitted-to-trade stocks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nseindia/index-constituents" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"index": "NIFTY 50"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `index` | string | Yes | NSE index name, e.g. `NIFTY 50` (case-insensitive), or the market-watch list `SECURITIES IN F&O` or `PERMITTED TO TRADE`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "advances": 37,
  "constituents": [
    {
      "change": -2.25,
      "company_name": "HDFC BANK LIMITED",
      "free_float_market_cap": 13125211745486.11,
      "high": 861.8,
      "identifier": "HDFCBANKEQN",
      "last": 857.55,
      "last_update_time": "2026-12-28 16:00:27",
      "low": 851.1,
      "open": 860,
      "percent_change": -0.26,
      "percent_change_30d": 0.03,
      "percent_change_365d": -13.56,
      "previous_close": 859.8,
      "series": "EQ",
      "symbol": "HDFCBANK",
      "value": 13019021230,
      "volume": 15191390,
      "year_high": 1006.4,
      "year_low": 669.2
    }
  ],
  "count": 50,
  "country": "IN",
  "currency": "INR",
  "declines": 11,
  "exchange": "NSE",
  "index": "NIFTY 50",
  "index_quote": {
    "change": 110.25,
    "high": 25390.65,
    "last": 25390.65,
    "last_update_time": "2026-12-28 15:50:00",
    "low": 25163.55,
    "open": 25280.8,
    "percent_change": 0.44,
    "percent_change_30d": -0.85,
    "percent_change_365d": -2.5,
    "previous_close": 25280.4,
    "year_high": 26373.2,
    "year_low": 22179.9
  },
  "observed_at_ms": 1798474537541,
  "source_url": "https://www.nseindia.com/api/NextApi/apiClient/marketWatchApi?functionName=getIndicesData&symbol=NIFTY+50",
  "unchanged": 2
}
```

### Response fields

| Field | Meaning |
|---|---|
| `index` | The name of the requested NSE index or market-watch category. |
| `advances` | The number of constituent stocks trading above their previous closing price. |
| `declines` | The number of constituent stocks trading below their previous closing price. |
| `index_quote.last` | The latest price level of the parent index in INR, or null if querying non-index watchlists. |
| `constituents[].symbol` | The NSE trading ticker symbol for the constituent company. |
| `constituents[].last` | The last traded price of the constituent stock in INR. |
| `constituents[].free_float_market_cap` | The free-float market capitalization of the constituent company in INR. |
| `constituents[].percent_change` | The percentage change in the constituent stock's price relative to its previous close. |
| `constituents[].volume` | The total number of shares traded for the constituent during the current session. |

### Notes

- Valid index names can be looked up using [nseindia/indices](indices.md).
- The `index` parameter is case-insensitive and accepts market-watch lists like `SECURITIES IN F&O` and `PERMITTED TO TRADE`, which return `index_quote: null`.
- Queries with unrecognized or invalid index names will return a `not_found` error status.
- Data comes from NSE India and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nseindia/index-constituents.json`](../../../catalog/models/nseindia/index-constituents.json) · Store page: https://www.sandbase.ai/model/nseindia/index-constituents
