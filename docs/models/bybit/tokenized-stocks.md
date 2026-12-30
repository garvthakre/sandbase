# Bybit Tokenized Stocks API: pricing, parameters and code examples

`bybit/tokenized-stocks` · data API · Bybit · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bybit.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bybit%2Ftokenized-stocks#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover tokenized stock symbols (SOXL-US, NVDA-US) and their prices; filter with `query` on ticker or company name.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bybit%2Ftokenized-stocks#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bybit%2Ftokenized-stocks#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bybit/tokenized-stocks"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bybit/tokenized-stocks', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bybit/tokenized-stocks", {});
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
	result, err := c.Run(ctx, "bybit/tokenized-stocks", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bybit/tokenized-stocks` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum rows to return (1-1000, default 50).  |
| `query` | string |  | Optional case-insensitive substring filter on the symbol (and name where the list has one). Omit for the whole list.  |

## Details

This API returns a list of Bybit tokenized US equities (xStocks/RWA) sorted by market capitalization, including trading symbols, tickers, company names, latest prices, and listing times. Requests accept an optional search string to filter equities by symbol or name, as well as a result limit.

### Use cases

- Discover valid trading symbols for tokenized equities available on the platform.
- Look up current prices and 24-hour price changes for specific companies using ticker searches.
- Rank and inspect the largest tokenized stocks by market capitalization.
- Identify recently listed tokenized stocks using listing timestamps.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bybit/tokenized-stocks" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum rows to return (1-1000, default 50). |
| `query` | string | No | Optional case-insensitive substring filter on the symbol (and name where the list has one). Omit for the whole list. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 50,
  "observed_at_ms": 1798474650480,
  "source_url": "https://www.bybit.com/x-api/rwa/api/v1/stocks/symbol/queryTradingList",
  "stocks": [
    {
      "change_24h": "-0.014709",
      "listed_at_ms": 1795080547000,
      "logo": "ANT.jpeg",
      "market_cap": "2099231169131.7002",
      "name": "Anthropic, PBC Class A Common Stock",
      "price": "154.74",
      "symbol": "ANT-US",
      "ticker": "ANT"
    }
  ],
  "time_now_ms": 1798474649825,
  "total": 2429
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of stock records returned in the current response. |
| `total` | Total count of tokenized stocks available matching the filter. |
| `stocks[].symbol` | Platform trading pair symbol for the tokenized equity, such as TSLA-US. |
| `stocks[].ticker` | Underlying equity ticker symbol, such as TSLA or GOOG. |
| `stocks[].name` | Full company name and share class description. |
| `stocks[].price` | Last traded price in USD, formatted as a numeric string. |
| `stocks[].change_24h` | Price change over the trailing 24 hours expressed as a decimal ratio string (e.g., -0.014709 represents approximately -1.47%). |
| `stocks[].market_cap` | Market capitalization in USD, formatted as a numeric string. |
| `stocks[].listed_at_ms` | Listing date and time expressed as a Unix millisecond timestamp. |

### Notes

- The `limit` parameter accepts values from 1 to 1000 and defaults to 50.
- The `query` parameter performs an optional case-insensitive substring search against the symbol and company name.
- To retrieve historical OHLCV candlestick data for any discovered symbol, query [bybit/spot-klines](spot-klines.md).
- Data comes from Bybit and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bybit/tokenized-stocks.json`](../../../catalog/models/bybit/tokenized-stocks.json) · Store page: https://www.sandbase.ai/model/bybit/tokenized-stocks
