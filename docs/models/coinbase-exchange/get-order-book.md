# Coinbase Exchange Order Book API: pricing, parameters and code examples

`coinbase-exchange/get-order-book` · data API · Coinbase Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/coinbase-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=coinbase-exchange%2Fget-order-book#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Liquidity and spread at a point in time; use `depth` to bound the payload.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=coinbase-exchange%2Fget-order-book#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=coinbase-exchange%2Fget-order-book#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "coinbase-exchange/get-order-book", "product_id": "BTC-USD"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('coinbase-exchange/get-order-book', {'product_id': 'BTC-USD'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("coinbase-exchange/get-order-book", {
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
	result, err := c.Run(ctx, "coinbase-exchange/get-order-book", sandbase.Params{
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

Same call via the path form: `POST /v1/api/coinbase-exchange/get-order-book` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `depth` | number |  | Maximum price levels per side to return for level 2 (level 1 always has one).  |
| `level` | number |  | 1 = best bid/ask only (default); 2 = aggregated book truncated to `depth`.  |
| `product_id` | string | yes | Trading pair id `BASE-QUOTE` as listed by `list_products`, e.g. `BTC-USD`, `USELESS-USD`. Case-insensitive; the canonical upper-case id is returned. Pattern: ^[A-Za-z0-9]{1,20}-[A-Za-z0-9]{1,20}$.  |

## Details

This API returns the current aggregated order book for a specified trading pair, displaying open bids and asks grouped by price level. It requires a product_id identifier and optionally accepts level and depth parameters to control the depth of returned orders.

### Use cases

- Calculating the instantaneous bid-ask spread and top-of-book liquidity.
- Evaluating price slippage and market impact for large market orders across multiple price tiers.
- Analyzing order book imbalance between aggregate buy and sell interest.
- Checking whether a trading pair is in continuous trading or active auction mode.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/coinbase-exchange/get-order-book" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": "BTC-USD"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `depth` | number | No | Maximum price levels per side to return for level 2 (level 1 always has one). |
| `level` | number | No | 1 = best bid/ask only (default); 2 = aggregated book truncated to `depth`. |
| `product_id` | string | Yes | Trading pair id `BASE-QUOTE` as listed by `list_products`, e.g. `BTC-USD`, `USELESS-USD`. Case-insensitive; the canonical upper-case id is returned. Pattern: ^[A-Za-z0-9]{1,20}-[A-Za-z0-9]{1,20}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "ask_levels_total": 1,
  "asks": [
    {
      "num_orders": 1,
      "price": "47167.55",
      "size": "0.00014898"
    }
  ],
  "auction": null,
  "auction_mode": false,
  "bid_levels_total": 1,
  "bids": [
    {
      "num_orders": 4,
      "price": "47167.54",
      "size": "0.01421102"
    }
  ],
  "depth": 1,
  "level": 1,
  "observed_at_ms": 1797263026725,
  "product_id": "BTC-USD",
  "sequence": 141884125598,
  "source_url": "https://api.exchange.coinbase.com/products/BTC-USD/book?level=1",
  "time": "2026-12-14T15:43:44.593045252Z",
  "truncated": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product_id` | The canonical uppercase trading pair identifier, such as BTC-USD. |
| `sequence` | An integer sequence number representing the state update counter of the book. |
| `time` | The UTC timestamp of the order book snapshot formatted in ISO 8601. |
| `bids[].price` | The bid offer price expressed as a string in quote currency. |
| `bids[].size` | The aggregate quantity available to buy at this price level in base currency units. |
| `bids[].num_orders` | The total number of individual open orders aggregated at this bid price level. |
| `asks[].price` | The ask offer price expressed as a string in quote currency. |
| `asks[].size` | The aggregate quantity available to sell at this price level in base currency units. |
| `auction_mode` | Boolean indicator showing true if the market is currently undergoing an auction process instead of standard continuous matching. |

### Notes

- The product_id parameter is case-insensitive and requires standard BASE-QUOTE format; available pairs can be checked via [coinbase-exchange/list-products](list-products.md).
- Setting level to 1 returns only the best bid and ask, whereas level 2 returns aggregated tiers up to the specified depth value per side.
- All price and size quantities are returned as decimal strings rather than floating-point numbers to preserve numerical precision.
- To view executed transactions rather than open resting liquidity, query [coinbase-exchange/list-trades](list-trades.md).
- Data comes from Coinbase Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/coinbase-exchange/get-order-book.json`](../../../catalog/models/coinbase-exchange/get-order-book.json) · Store page: https://www.sandbase.ai/model/coinbase-exchange/get-order-book
