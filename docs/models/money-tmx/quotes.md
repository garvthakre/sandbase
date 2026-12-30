# TMX Money Quotes API: pricing, parameters and code examples

`money-tmx/quotes` · data API · TMX Money · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tmx-money.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=money-tmx%2Fquotes#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need current prices for several TSX/TSXV/US symbols or an index level.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=money-tmx%2Fquotes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=money-tmx%2Fquotes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "money-tmx/quotes", "symbols": ["RY", "^TSX"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('money-tmx/quotes', {'symbols': ['RY', '^TSX']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("money-tmx/quotes", {
  "symbols": [
    "RY",
    "^TSX"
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
	result, err := c.Run(ctx, "money-tmx/quotes", sandbase.Params{
		"symbols": []any{"RY", "^TSX"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/money-tmx/quotes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `symbols` | array | yes | Symbols.  |

## Details

The TMX Money Quotes API returns current market quotes, daily price ranges, and trading volumes for up to 25 securities in a single request. It accepts an array of ticker symbols covering Canadian equities, ETFs, market indices, and cross-listed US stocks. Unrecognized symbols are identified in the response, while valid items return real-time or delayed trading statistics.

### Use cases

- Displaying real-time benchmark index levels alongside core portfolio holdings.
- Updating stock watchlists with current trading prices, net change, and percentage change.
- Monitoring intraday trading volume and high/low spreads across Canadian-listed equities.
- Checking current quotes for US-listed instruments using cross-market ticker identifiers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/money-tmx/quotes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbols": ["RY", "^TSX"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `symbols` | array<string> | Yes | Symbols. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 2,
  "missing": [],
  "observed_at_ms": 1798477679786,
  "quotes": [
    {
      "change": 0.37,
      "change_percent": 0.141211,
      "exchange": "TSX",
      "high": 263.45,
      "low": 261.9,
      "name": "Royal Bank of Canada",
      "open": 262.92,
      "prev_close": 262.02,
      "price": 262.39,
      "source_url": "https://money.tmx.com/en/quote/RY",
      "symbol": "RY",
      "volume": 393123
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of valid symbols successfully resolved and returned in the quotes list. |
| `missing` | A list of requested ticker symbols that could not be found or recognized by the exchange platform. |
| `observed_at_ms` | The timestamp indicating when the quote data was retrieved, formatted as milliseconds since Unix epoch. |
| `quotes[].symbol` | The ticker symbol of the instrument, including prefixes for indices like `^TSX` or suffixes like `:US`. |
| `quotes[].price` | The current trading price or latest index value in the currency of the listing exchange. |
| `quotes[].change` | The net price difference between the current price and the previous closing price. |
| `quotes[].change_percent` | The percentage change from the previous close, expressed as a numeric value. |
| `quotes[].volume` | The cumulative number of shares or units traded during the current session. |
| `quotes[].exchange` | The primary exchange where the symbol is traded, such as TSX. |

### Notes

- You can request up to 25 symbols at once; prefix indices with a caret (such as `^TSX`) and US symbols with `:US` (such as `SHOP:US`).
- If none of the supplied symbols exist, the request fails with a `not_found` error; partially matched requests place unrecognized tickers in the `missing` array.
- To search for valid ticker codes before requesting quotes, use [money-tmx/search-symbols](search-symbols.md).
- For historical end-of-day candles rather than current snapshots, query [money-tmx/price-history](price-history.md).
- Data comes from TMX Money and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/money-tmx/quotes.json`](../../../catalog/models/money-tmx/quotes.json) · Store page: https://www.sandbase.ai/model/money-tmx/quotes
