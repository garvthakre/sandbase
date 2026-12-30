# TMX Money Market Movers API: pricing, parameters and code examples

`money-tmx/market-movers` · data API · TMX Money · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tmx-money.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=money-tmx%2Fmarket-movers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You want today's most traded TSX stocks.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=money-tmx%2Fmarket-movers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=money-tmx%2Fmarket-movers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "money-tmx/market-movers"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('money-tmx/market-movers', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("money-tmx/market-movers", {});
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
	result, err := c.Run(ctx, "money-tmx/market-movers", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/money-tmx/market-movers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `sort_by` | string |  | Sort by.  |

## Details

This API returns the most active stocks on the Toronto Stock Exchange (TSX) for the latest trading session, including current price, daily change, trading volume, and 52-week price ranges. It takes optional parameters to control the number of results returned and the sorting metric.

### Use cases

- Displaying a leaderboard of the most actively traded TSX stocks on an investment portal.
- Screening high-liquidity Canadian equities for intraday momentum trading strategies.
- Detecting unusual trading activity by comparing session volume and trade counts across major listings.
- Populating market summary widgets with top daily volume leaders.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/money-tmx/market-movers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `sort_by` | string | No | Sort by. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "exchange": "TSX",
  "movers": [
    {
      "change": 0.3,
      "change_percent": 0.456413,
      "exchange_code": "TSX",
      "high": 66.44,
      "low": 65.5,
      "name": "Canadian Natural Resources Limited",
      "open": 65.66,
      "price": 66.03,
      "rank": 1,
      "source_url": "https://money.tmx.com/en/quote/CNQ",
      "symbol": "CNQ",
      "trades": 7154,
      "volume": 5916073,
      "week52_high": 78.6,
      "week52_low": 41.675
    }
  ],
  "observed_at_ms": 1798474597791,
  "sort_by": "volume",
  "source_url": "https://money.tmx.com/en"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of mover records returned in the current response. |
| `exchange` | The exchange identifier for the returned listings, typically TSX. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the data was retrieved. |
| `movers[].rank` | The position of the stock in the sorted market movers list, starting at 1. |
| `movers[].symbol` | The stock ticker symbol on the Toronto Stock Exchange. |
| `movers[].price` | The latest traded share price in CAD. |
| `movers[].change_percent` | The percentage price change relative to the previous trading session close. |
| `movers[].volume` | Total number of shares traded during the current session. |
| `movers[].trades` | The number of discrete transactions executed for the stock during the session. |
| `movers[].week52_high` | The highest price recorded for the stock over the trailing 52 weeks. |

### Notes

- This endpoint only supports TSX listings; requests do not return data for other exchange codes.
- The request body accepts optional `limit` to control array length and `sort_by` (such as `volume`) to define the ranking criteria.
- To retrieve comprehensive real-time or historical data for any returned symbol, use [money-tmx/quotes](quotes.md) or [money-tmx/price-history](price-history.md).
- Data comes from TMX Money and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/money-tmx/market-movers.json`](../../../catalog/models/money-tmx/market-movers.json) · Store page: https://www.sandbase.ai/model/money-tmx/market-movers
