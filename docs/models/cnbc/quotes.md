# CNBC Quotes API: pricing, parameters and code examples

`cnbc/quotes` · data API · CNBC · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cnbc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cnbc%2Fquotes#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Current price, change, day range and volume for known CNBC symbols; use symbol_suggest to find a symbol first.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cnbc%2Fquotes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cnbc%2Fquotes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cnbc/quotes", "symbols": ["AAPL", "MSFT", ".DJI"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cnbc/quotes', {'symbols': ['AAPL', 'MSFT', '.DJI']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cnbc/quotes", {
  "symbols": [
    "AAPL",
    "MSFT",
    ".DJI"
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
	result, err := c.Run(ctx, "cnbc/quotes", sandbase.Params{
		"symbols": []any{"AAPL", "MSFT", ".DJI"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cnbc/quotes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `symbols` | array | yes | CNBC symbols, e.g. AAPL, .DJI, US10Y, @CL.1, EUR=, BTC.CM=  |

## Details

The CNBC Quotes API returns market data for up to 20 instruments per request, including regular-session price, daily change, high/low range, and trading volume. It requires an array of symbols formatted in CNBC notation, covering stocks, indices, government yields, select futures, currencies, and cryptocurrencies. Both verbatim display strings and parsed numeric values are provided for each instrument.

### Use cases

- Displaying current regular-session prices and daily percentage changes for a portfolio watchlist.
- Tracking benchmark market indices, Treasury yields, and commodity futures on a financial dashboard.
- Checking whether quote data for international venues or OTC instruments is delayed or real-time.
- Identifying unlisted or unsupported ticker symbols by inspecting the missing symbols list.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cnbc/quotes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbols": ["AAPL", "MSFT", ".DJI"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `symbols` | array<string> | Yes | CNBC symbols, e.g. AAPL, .DJI, US10Y, @CL.1, EUR=, BTC.CM= |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 3,
  "missing": [],
  "observed_at_ms": 1798442305283,
  "quotes": [
    {
      "beta": "1.06",
      "change": "+3.24",
      "change_percent": 0.9373,
      "change_value": 3.24,
      "country_code": "US",
      "currency": "USD",
      "dividend": "1.08",
      "dividend_yield": "0.31%",
      "exchange": "NASDAQ",
      "high": "0.00",
      "high_value": 0,
      "issue_id": 36276,
      "last": "345.67",
      "last_time": "12/24/26 EST",
      "last_time_min_age_minutes": 4458,
      "last_time_utc_offset": "-05:00",
      "last_value": 345.67,
      "low": "0.00",
      "low_value": 0,
      "name": "Apple Inc.",
      "previous_close": "345.67",
      "previous_close_value": 345.67,
      "real_time": true,
      "short_name": "AAPL",
      "sub_type": "STOCK",
      "symbol": "AAPL",
      "ticker_symbol": "NASDAQ AAPL",
      "type": "security",
      "unit": null,
      "url": null,
      "volume": "12,755,198",
      "volume_value": 12755198
    }
  ],
  "requested": [
    "AAPL"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observed_at_ms` | Unix timestamp in milliseconds representing when the API observed the quote batch. |
| `quotes[].symbol` | The instrument identifier formatted in CNBC notation, such as AAPL, .DJI, or @CL.1. |
| `quotes[].last_value` | The parsed numeric price of the last regular-session trade, which remains the official close outside market hours. |
| `quotes[].change_percent` | The percentage price change calculated against the previous session close. |
| `quotes[].volume_value` | The parsed total number of shares or contracts traded during the regular session. |
| `quotes[].real_time` | Boolean flag indicating if the feed is real-time (true) or delayed (false, common for futures, OTC, and non-US venues). |
| `quotes[].last_time` | The verbatim timestamp and timezone label reported by the exchange feed, or a date string if carrying a previous close. |
| `quotes[].last_time_min_age_minutes` | The minimum elapsed time in minutes between the last printed trade and observed_at_ms. |

### Notes

- Requests accept up to 20 symbols in CNBC notation; look up supported tickers using [cnbc/symbol-suggest](symbol-suggest.md).
- Quotes only cover regular trading hours and do not include pre-market or after-hours trades; after market close, the last price remains static until the next open.
- The real_time property denotes feed latency rather than whether an exchange is currently open for trading.
- Symbols unsupported by CNBC (such as CME root codes like @ES.1 or direct KRX-listed stock codes) appear in the missing array.
- Data comes from CNBC and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cnbc/quotes.json`](../../../catalog/models/cnbc/quotes.json) · Store page: https://www.sandbase.ai/model/cnbc/quotes
