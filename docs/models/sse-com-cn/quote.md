# Shanghai Stock Exchange Quote API: pricing, parameters and code examples

`sse-com-cn/quote` · data API · Shanghai Stock Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/shanghai-stock-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sse-com-cn%2Fquote#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Current prices for Shanghai stocks (600000) or SSE indices (000001 SSE Composite, 000688 STAR 50).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sse-com-cn%2Fquote#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sse-com-cn%2Fquote#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sse-com-cn/quote", "codes": ["600000", "000001"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sse-com-cn/quote', {'codes': ['600000', '000001']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sse-com-cn/quote", {
  "codes": [
    "600000",
    "000001"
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
	result, err := c.Run(ctx, "sse-com-cn/quote", sandbase.Params{
		"codes": []any{"600000", "000001"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sse-com-cn/quote` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `codes` | array | yes | 1 to 50 six-digit codes.  |

## Details

This API provides real-time or latest-session market quotes for Shanghai Stock Exchange (SSE) equities and indices. It accepts an array of up to 50 six-digit ticker codes. Returned data includes current price, daily price change, open, high, low, turnover, volume, and trading phase.

### Use cases

- Display real-time prices and daily percentage changes for a custom watchlist of Shanghai-listed stocks.
- Track the current value, high, and low of core SSE benchmark indices like the SSE Composite.
- Monitor trading phases and transaction turnover across individual portfolio holdings during market hours.
- Capture session open, high, low, and previous close values to compute daily range metrics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sse-com-cn/quote" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"codes": ["600000", "000001"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `codes` | array<string> | Yes | 1 to 50 six-digit codes. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 2,
  "currency": "CNY",
  "missing": [],
  "observed_at_ms": 1798477775081,
  "quote_date": "2026-12-28",
  "quote_time": "16:29:00",
  "quotes": [
    {
      "amount_cny": 678154852,
      "change": 0.2,
      "change_pct": 1.83,
      "code": "600000",
      "high": 11.13,
      "kind": "security",
      "last": 11.1,
      "low": 10.88,
      "name": "浦发银行",
      "open": 10.97,
      "prev_close": 10.9,
      "trade_phase": "E110",
      "url": "https://www.sse.com.cn/assortment/stock/list/info/price/index.shtml?COMPANY_CODE=600000",
      "volume": 61560316
    }
  ],
  "source_url": "https://yunhq.sse.com.cn:32042/v1/sh1/list/self/600000_000001?select=code%2Cname%2Clast%2Cchg_rate%2Cchange%2Camount%2Cvolume%2Copen%2Cprev_close%2Chigh%2Clo..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `quotes[].code` | Six-digit identifier for the stock or index. |
| `quotes[].last` | Most recent traded price or index point value in CNY. |
| `quotes[].change_pct` | Percentage change relative to the previous closing price. |
| `quotes[].amount_cny` | Total trading turnover value accumulated during the session, expressed in CNY. |
| `quotes[].volume` | Total volume of shares or units traded during the session. |
| `quotes[].kind` | Type of instrument, indicating whether the entry is a "security" or an "index". |
| `quotes[].trade_phase` | Current trading phase code (such as "E110") for securities, or null for indices. |
| `missing` | List of submitted codes that were not recognized by the exchange quote service. |
| `quote_date` | Calendar date of the quote in YYYY-MM-DD format. |

### Notes

- The request body requires a `codes` array containing between 1 and 50 six-digit string codes.
- Unrecognized symbols appear in the `missing` array; if none of the submitted codes exist, the endpoint returns a not_found error.
- To look up valid equity codes prior to requesting quotes, consult [sse-com-cn/listed-stocks](listed-stocks.md).
- Data comes from Shanghai Stock Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sse-com-cn/quote.json`](../../../catalog/models/sse-com-cn/quote.json) · Store page: https://www.sandbase.ai/model/sse-com-cn/quote
