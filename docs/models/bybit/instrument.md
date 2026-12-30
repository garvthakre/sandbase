# Bybit Instrument API: pricing, parameters and code examples

`bybit/instrument` · data API · Bybit · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bybit.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bybit%2Finstrument#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After `prices` or `search` gave you a symbol, to read its trading rules.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bybit%2Finstrument#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bybit%2Finstrument#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bybit/instrument", "symbol": "SOXLUSDT"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bybit/instrument', {'symbol': 'SOXLUSDT'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bybit/instrument", {
  "symbol": "SOXLUSDT"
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
	result, err := c.Run(ctx, "bybit/instrument", sandbase.Params{
		"symbol": "SOXLUSDT",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bybit/instrument` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `symbol` | string | yes | Bybit derivatives symbol name as the site states it, e.g. KORUUSDT, SOXLUSDT, BTCUSDT (USDT perpetual), BTCPERP (USDC perpetual), BTCUSD (inverse). Pattern: ^[A-Z0-9]{2,30}$.  |

## Details

This API returns the full contract specifications and trading rules for a single Bybit derivatives instrument, including lot sizes, tick sizes, leverage limits, and order quantity constraints. It requires a single derivative symbol name passed in the request body.

### Use cases

- Validate order parameters against minimum quantity, lot size, and tick size limits before submitting trades.
- Check allowed leverage boundaries for risk management calculations on specific derivative instruments.
- Confirm whether an instrument is active, pre-listing, or supports copy trading prior to routing strategies.
- Retrieve settle coins and contract types after discovering symbols via [bybit/search](search.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bybit/instrument" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "SOXLUSDT"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `symbol` | string | Yes | Bybit derivatives symbol name as the site states it, e.g. KORUUSDT, SOXLUSDT, BTCUSDT (USDT perpetual), BTCPERP (USDC perpetual), BTCUSD (inverse). Pattern: ^[A-Z0-9]{2,30}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "base_currency": "SOXL",
  "contract_status": "Trading",
  "contract_type": "LinearPerpetual",
  "is_pre_listing": false,
  "lot_size": "0.01",
  "market": "US",
  "max_leverage_e2": "1000",
  "max_new_market_order_qty": "10750.00",
  "max_new_order_qty": "43000.00",
  "min_leverage_e2": "100",
  "min_notional_value": "5",
  "min_qty": "0.01",
  "observed_at_ms": 1798474645852,
  "price_scale": 8,
  "qty_unit": "SOXL",
  "quote_currency": "USDT",
  "settle_coin": "USDT",
  "source_url": "https://www.bybit.com/x-api/contract/v5/product/dynamic-symbol-item?symbol=SOXLUSDT",
  "start_trading_time_ms": 1779178631000,
  "support_copy_trade": true,
  "symbol": "SOXLUSDT",
  "symbol_id": 2669,
  "symbol_tags": [
    "ETF"
  ],
  "tick_size": "0.01",
  "time_now_ms": 1798474645642,
  "underlying_type": 2,
  "url": "https://www.bybit.com/trade/usdt/SOXLUSDT"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `symbol` | The market identifier for the Bybit derivatives contract, such as SOXLUSDT. |
| `contract_status` | The current operational state of the contract, such as Trading. |
| `contract_type` | The instrument classification, such as LinearPerpetual or Inverse. |
| `tick_size` | The minimum price movement increment for quotes and orders as a decimal string. |
| `lot_size` | The step size increment for order quantities as a decimal string. |
| `min_qty` | The minimum allowable order quantity denominated in the base asset. |
| `min_notional_value` | The minimum required total order value in quote currency units. |
| `max_leverage_e2` | The maximum allowed leverage multiplied by 100, where 1000 represents 10x. |
| `settle_coin` | The currency asset used to settle margin, profit, and loss. |
| `symbol_tags[]` | Category and classification tags associated with the contract, such as ETF or Trending. |

### Notes

- The symbol parameter must be an uppercase string between 2 and 30 characters, matching patterns like USDT perpetuals (SOXLUSDT), USDC perpetuals (BTCPERP), or inverse contracts (BTCUSD).
- Unknown or invalid symbols return a not found error rather than an empty payload.
- Leverage limits (min_leverage_e2 and max_leverage_e2) are scaled by a factor of 100.
- Use [bybit/derivatives-symbols](derivatives-symbols.md) or [bybit/prices](prices.md) to find active symbol identifiers before querying trading rules.
- Data comes from Bybit and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bybit/instrument.json`](../../../catalog/models/bybit/instrument.json) · Store page: https://www.sandbase.ai/model/bybit/instrument
