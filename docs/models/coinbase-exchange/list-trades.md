# Coinbase Exchange Trade History API: pricing, parameters and code examples

`coinbase-exchange/list-trades` · data API · Coinbase Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/coinbase-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=coinbase-exchange%2Flist-trades#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Tick-level trade history; walk `next_after` backwards for a backfill, or poll with `before` set to the newest trade id you have.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=coinbase-exchange%2Flist-trades#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=coinbase-exchange%2Flist-trades#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "coinbase-exchange/list-trades", "product_id": "BTC-USD"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('coinbase-exchange/list-trades', {'product_id': 'BTC-USD'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("coinbase-exchange/list-trades", {
  "product_id": "BTC-USD"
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
	result, err := c.Run(ctx, "coinbase-exchange/list-trades", sandbase.Params{
		"product_id": "BTC-USD",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/coinbase-exchange/list-trades` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `after` | number |  | Return trades with an id lower than this (older). Use `next_after` from the previous page. Mutually exclusive with `before`.  |
| `limit` | number |  | Trades per page.  |
| `before` | number |  | Return trades with an id higher than this (newer). Mutually exclusive with `after`.  |
| `product_id` | string | yes | Trading pair id `BASE-QUOTE` as listed by `list_products`, e.g. `BTC-USD`, `USELESS-USD`. Case-insensitive; the canonical upper-case id is returned. Pattern: ^[A-Za-z0-9]{1,20}-[A-Za-z0-9]{1,20}$.  |

## Details

This API returns individual executed trades for a specified currency pair, ordered newest first, with up to 1,000 trades per response. It requires a `product_id` such as `BTC-USD` and accepts cursor and limit parameters for navigating historical or new executions.

### Use cases

- Backfilling historical tick data by walking backwards using `next_after` cursors.
- Streaming recent executions into a local store by polling with the `before` parameter set to the latest known trade ID.
- Calculating volume-weighted average price (VWAP) over short intraday execution windows.
- Auditing market taker trade directions and execution price slippage.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/coinbase-exchange/list-trades" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": "BTC-USD"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `after` | number | No | Return trades with an id lower than this (older). Use `next_after` from the previous page. Mutually exclusive with `before`. |
| `before` | number | No | Return trades with an id higher than this (newer). Mutually exclusive with `after`. |
| `limit` | number | No | Trades per page. |
| `product_id` | string | Yes | Trading pair id `BASE-QUOTE` as listed by `list_products`, e.g. `BTC-USD`, `USELESS-USD`. Case-insensitive; the canonical upper-case id is returned. Pattern: ^[A-Za-z0-9]{1,20}-[A-Za-z0-9]{1,20}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "after": null,
  "before": null,
  "count": 100,
  "limit": 100,
  "newest_before": 1185704813,
  "next_after": 1185704714,
  "observed_at_ms": 1797263032926,
  "product_id": "BTC-USD",
  "source_url": "https://api.exchange.coinbase.com/products/BTC-USD/trades?limit=100",
  "trades": [
    {
      "price": "47183.01000000",
      "side": "sell",
      "size": "0.00021471",
      "time": "2026-12-14T15:43:48.944742Z",
      "trade_id": 1185704813
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of trade records returned in the current response page. |
| `newest_before` | The trade ID cursor representing the newest execution in the current batch, used to query for subsequent newer trades. |
| `next_after` | The trade ID cursor to supply in the `after` request parameter to retrieve the next set of older trades. |
| `product_id` | The canonical upper-case product identifier for the trading pair. |
| `trades[].trade_id` | Unique integer identifier for the executed trade. |
| `trades[].price` | Execution price per unit of the base currency, represented as a decimal string in quote currency units. |
| `trades[].size` | Amount of base currency transacted in the trade, formatted as a decimal string. |
| `trades[].side` | Maker order side taken by the trade, typically 'buy' or 'sell'. |
| `trades[].time` | Execution timestamp formatted as an ISO 8601 UTC date-time string. |

### Notes

- The `after` and `before` query parameters are mutually exclusive trade ID cursors: use `after` to page backward into older trades and `before` to page forward into newer trades.
- The `product_id` must follow the format `BASE-QUOTE` (such as `BTC-USD`), which can be verified using [coinbase-exchange/list-products](list-products.md).
- To retrieve aggregated price bars instead of individual execution ticks, refer to [coinbase-exchange/get-candles](get-candles.md).
- Data comes from Coinbase Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/coinbase-exchange/list-trades.json`](../../../catalog/models/coinbase-exchange/list-trades.json) · Store page: https://www.sandbase.ai/model/coinbase-exchange/list-trades
