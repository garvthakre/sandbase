# Kalshi Market Order Book API: pricing, parameters and code examples

`kalshi/markets-orderbook` · data API · Kalshi · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kalshi.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kalshi%2Fmarkets-orderbook#inspect)

**Price:** $0.02 per call · **Modes:** sync

Get Kalshi Market OrderBook from Kalshi. Returns the official Kalshi API response unchanged.

## Pricing

- **$0.02 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kalshi%2Fmarkets-orderbook#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kalshi%2Fmarkets-orderbook#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kalshi/markets-orderbook", "ticker": "KXHIGHNY-26OCT31-B60.5"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kalshi/markets-orderbook', {'ticker': 'KXHIGHNY-26OCT31-B60.5'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kalshi/markets-orderbook", {
  "ticker": "KXHIGHNY-26OCT31-B60.5"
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
	result, err := c.Run(ctx, "kalshi/markets-orderbook", sandbase.Params{
		"ticker": "KXHIGHNY-26OCT31-B60.5",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kalshi/markets-orderbook` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `depth` | integer |  | Depth of the orderbook to retrieve (0 or negative means all levels, 1-100 for specific depth) default `0`; range 0–100 |
| `ticker` | string | yes | Market ticker  |

## Details

Returns the current order book for one Kalshi market. You pass the market `ticker`, and you can limit the number of price levels with `depth`.

### Use cases

- Check the bid side of a Kalshi market before placing an order.
- Track how the `yes_dollars` and `no_dollars` books change over time for a single market.
- Detect markets with no resting orders by checking for empty lists.
- Chart order book depth for a weather market such as a New York daily high temperature.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kalshi/markets-orderbook" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ticker": "KXHIGHNY-26OCT31-B60.5"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ticker` | string | Yes | Market ticker |
| `depth` | integer | No | Depth of the orderbook to retrieve (0 or negative means all levels, 1-100 for specific depth) |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "orderbook_fp": {
    "no_dollars": [],
    "yes_dollars": []
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `orderbook_fp` | Top-level object that holds the order book for the requested market. |
| `orderbook_fp.yes_dollars` | List of price levels on the yes side of the book. The list is empty in the sample response, which means no yes orders were listed. |
| `orderbook_fp.no_dollars` | List of price levels on the no side of the book. The list is empty in the sample response, which means no no orders were listed. |

### Notes

- Get the `ticker` value from [Kalshi Get Kalshi Markets](markets.md). Use the market's ticker, not the event ticker.
- Set `depth` from 1 to 100 to limit the number of levels. The default `0` returns all levels.
- Both lists can come back empty, as in the example for `KXHIGHNY-26OCT31-B60.5`.
- For the last price of a market, call [Kalshi Get Market Price](markets-by-ticker.md).

### Pricing

$0.02 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kalshi/markets-orderbook.json`](../../../catalog/models/kalshi/markets-orderbook.json) · Store page: https://www.sandbase.ai/model/kalshi/markets-orderbook
