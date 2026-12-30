# Twelve Data Prices Quote API: pricing, parameters and code examples

`twelvedata/prices-quote` · data API · Twelve Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/twelve-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twelvedata%2Fprices-quote#inspect)

**Price:** variable (reference: $0.2) · **Modes:** sync

Read the latest quote for one stock, forex pair, or cryptocurrency: open, high, low, close, volume, change, and the 52-week range.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.2)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twelvedata%2Fprices-quote#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twelvedata%2Fprices-quote#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twelvedata/prices-quote", "symbol": "AAPL"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twelvedata/prices-quote', {'symbol': 'AAPL'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twelvedata/prices-quote", {
  "symbol": "AAPL"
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
	result, err := c.Run(ctx, "twelvedata/prices-quote", sandbase.Params{
		"symbol": "AAPL",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twelvedata/prices-quote` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dp` | number |  | Decimal places from 0 to 11. Default 5.  |
| `eod` | boolean |  | When true, return the closed session instead of the live bar. Default false.  |
| `figi` | string |  | FIGI for one instrument. Twelve Data limits this parameter to Ultra and Enterprise plans.  |
| `isin` | string |  | ISIN for one instrument. Returning ISIN values in the body needs the ISIN add-on.  |
| `type` | string |  | Asset class, used to disambiguate a ticker.  |
| `cusip` | string |  | CUSIP for one instrument. Returning CUSIP values in the body needs the CUSIP add-on.  |
| `symbol` | string |  | Ticker. One instrument, such as AAPL, EUR/USD, or BTC/USD. A comma-separated list is not accepted.  |
| `country` | string |  | Country name or ISO code, such as United States or US.  |
| `prepost` | boolean |  | Include US equity pre-market and post-market data. Twelve Data limits this to Pro and Venture plans and above, at 1min, 5min, 15min, and 30min. Default false.  |
| `exchange` | string |  | Exchange name, such as NASDAQ.  |
| `interval` | string |  | Bar size. Defaults to 1day when omitted.  |
| `mic_code` | string |  | ISO 10383 MIC, such as XNAS.  |
| `timezone` | string |  | Exchange, UTC, or an IANA name. Ignored for 1day, 1week, and 1month. Default Exchange.  |
| `rolling_period` | number |  | Hours for the crypto rolling change. Integer from 1 to 168. Default 24.  |
| `volume_time_period` | number |  | Periods used for average volume. The published default is 9. No maximum is published; values above 10000 are refused here.  |

## Details

This endpoint returns detailed market quote data for a single stock, forex pair, or cryptocurrency. Requests require an instrument identifier such as a ticker symbol, FIGI, ISIN, or CUSIP. Output includes open, high, low, close prices, traded volume, net change, and 52-week price metrics.

### Use cases

- Displaying open, high, low, and close prices on an individual stock overview page.
- Checking whether an equity is approaching its 52-week high or low boundary.
- Verifying real-time exchange open status alongside latest session trade volume.
- Calculating portfolio daily performance against the previous market close.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twelvedata/prices-quote" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "AAPL"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `symbol` | string | No | Ticker. One instrument, such as AAPL, EUR/USD, or BTC/USD. A comma-separated list is not accepted. |
| `figi` | string | No | FIGI for one instrument. Twelve Data limits this parameter to Ultra and Enterprise plans. |
| `isin` | string | No | ISIN for one instrument. Returning ISIN values in the body needs the ISIN add-on. |
| `cusip` | string | No | CUSIP for one instrument. Returning CUSIP values in the body needs the CUSIP add-on. |
| `exchange` | string | No | Exchange name, such as NASDAQ. |
| `mic_code` | string | No | ISO 10383 MIC, such as XNAS. |
| `country` | string | No | Country name or ISO code, such as United States or US. |
| `type` | string | No | Asset class, used to disambiguate a ticker. |
| `interval` | string | No | Bar size. Defaults to 1day when omitted. |
| `volume_time_period` | number | No | Periods used for average volume. The published default is 9. No maximum is published; values above 10000 are refused here. |
| `prepost` | boolean | No | Include US equity pre-market and post-market data. Twelve Data limits this to Pro and Venture plans and above, at 1min, 5min, 15min, and 30min. Default false. |
| `eod` | boolean | No | When true, return the closed session instead of the live bar. Default false. |
| `rolling_period` | number | No | Hours for the crypto rolling change. Integer from 1 to 168. Default 24. |
| `dp` | number | No | Decimal places from 0 to 11. Default 5. |
| `timezone` | string | No | Exchange, UTC, or an IANA name. Ignored for 1day, 1week, and 1month. Default Exchange. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "average_volume": "46018887",
  "change": "-1.47001",
  "close": "344.2",
  "currency": "USD",
  "datetime": "2026-12-28",
  "exchange": "NASDAQ",
  "fifty_two_week": {
    "high": "360.82999",
    "high_change": "-16.62999",
    "high_change_percent": "-4.60882",
    "low": "243.42000",
    "low_change": "100.78000",
    "low_change_percent": "41.40169",
    "range": "243.419998 - 360.829987"
  },
  "high": "347.99",
  "is_market_open": true,
  "last_quote_at": 1798477620,
  "low": "342.71",
  "mic_code": "XNGS",
  "name": "Apple",
  "open": "346.92",
  "percent_change": "-0.42526496",
  "previous_close": "345.67001",
  "symbol": "AAPL",
  "timestamp": 1798468200,
  "volume": "361070"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `symbol` | Ticker identifier of the instrument. |
| `close` | Latest trade or closing price represented as a decimal string. |
| `change` | Absolute price change relative to the previous close as a decimal string. |
| `percent_change` | Relative price change expressed as a percentage string. |
| `volume` | Number of shares or contracts traded during the period as a numeric string. |
| `is_market_open` | Boolean flag indicating if the exchange session is currently active. |
| `fifty_two_week.range` | Minimum and maximum trade prices over the trailing 52 weeks formatted as 'low - high'. |
| `datetime` | Date or timestamp of the quote session in ISO 8601 YYYY-MM-DD format. |

### Notes

- Requests accept only a single instrument per call; comma-separated ticker lists are rejected.
- Price, volume, and percentage values are returned as strings to maintain decimal precision.
- If only the latest price is required without OHLC or range metrics, use [twelvedata/prices-latest](prices-latest.md).
- To resolve company names or keywords to valid tickers prior to querying quotes, use [twelvedata/symbols-search](symbols-search.md).
- Data comes from Twelve Data and is returned as the source publishes it.

### Pricing

$0.2 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twelvedata/prices-quote.json`](../../../catalog/models/twelvedata/prices-quote.json) · Store page: https://www.sandbase.ai/model/twelvedata/prices-quote
