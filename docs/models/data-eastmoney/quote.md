# Eastmoney data center Quote API: pricing, parameters and code examples

`data-eastmoney/quote` · data API · Eastmoney data center · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/eastmoney-data-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-eastmoney%2Fquote#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Price and trading data for known codes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-eastmoney%2Fquote#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-eastmoney%2Fquote#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-eastmoney/quote", "securities": ["0.000504", "1.600519"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-eastmoney/quote', {'securities': ['0.000504', '1.600519']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-eastmoney/quote", {
  "securities": [
    "0.000504",
    "1.600519"
  ]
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
	result, err := c.Run(ctx, "data-eastmoney/quote", sandbase.Params{
		"securities": []any{"0.000504", "1.600519"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-eastmoney/quote` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `securities` | array | yes | 1-20 securities.  |

## Details

This API returns current market quote snapshots for Chinese A-share securities, including prices, open-high-low-close (OHLC) values, trading volumes, valuation metrics, and net capital inflows. It requires a list of 1 to 20 prefixed security identifiers. The response indicates whether the returned data is real-time or delayed.

### Use cases

- Displaying live prices, day changes, and trading volumes inside a multi-stock watchlist.
- Evaluating valuation multiples like trailing P/E (pe_ttm) and P/B across a batch of portfolio stocks.
- Tracking institutional capital movements through main-force net inflow metrics.
- Analyzing intraday volatility and turnover rates for specific A-share equities.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-eastmoney/quote" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"securities": ["0.000504", "1.600519"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `securities` | array<string> | Yes | 1-20 securities. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "delayed": true,
  "missing": [],
  "observed_at_ms": 1798477713528,
  "quotes": [
    {
      "amplitude_pct": 3.01,
      "change": -0.01,
      "change_pct": -0.16,
      "code": "000504",
      "float_market_cap": 2073471107,
      "high": 6.41,
      "low": 6.22,
      "main_net_inflow": 1355455,
      "market": 0,
      "market_cap": 2079145517,
      "name": "南华生物",
      "open": 6.3,
      "pb": 7.89,
      "pe_ttm": -693.07,
      "previous_close": 6.31,
      "price": 6.3,
      "quote_id": "0.000504",
      "quote_url": "https://quote.eastmoney.com/unify/r/0.000504",
      "turnover": 34321878.8,
      "turnover_rate_pct": 1.65,
      "volume_lots": 54418,
      "volume_ratio": 0.82
    }
  ],
  "requested": [
    "0.000504"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `delayed` | Boolean flag indicating whether the returned market data is delayed. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the snapshot was recorded. |
| `missing` | List of requested security identifiers that did not return quote data. |
| `quotes[].code` | The standard six-digit security code. |
| `quotes[].price` | Current trading price of the security. |
| `quotes[].change_pct` | Percentage change in price relative to the previous close. |
| `quotes[].turnover` | Total transaction value traded during the session in RMB. |
| `quotes[].volume_lots` | Total trading volume measured in lots. |
| `quotes[].main_net_inflow` | Net capital inflow from large and institutional orders in RMB. |
| `quotes[].pe_ttm` | Trailing twelve-month price-to-earnings ratio. |

### Notes

- Security identifiers must include the market prefix, such as `0.000504` for Shenzhen and `1.600519` for Shanghai.
- Each request accepts a minimum of 1 and a maximum of 20 security identifiers in the `securities` array.
- Invalid or unrecognized identifiers do not fail the request; they are listed in the `missing` array.
- If you only have a company name or bare ticker symbol, resolve it using [data-eastmoney/search-securities](search-securities.md) before requesting quotes.
- Data comes from Eastmoney data center and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-eastmoney/quote.json`](../../../catalog/models/data-eastmoney/quote.json) · Store page: https://www.sandbase.ai/model/data-eastmoney/quote
