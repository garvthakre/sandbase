# Coinbase Exchange Wrapped Asset Details API: pricing, parameters and code examples

`coinbase-exchange/get-wrapped-asset` · data API · Coinbase Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/coinbase-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=coinbase-exchange%2Fget-wrapped-asset#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

The cbETH:ETH conversion rate, APY and circulating supply.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=coinbase-exchange%2Fget-wrapped-asset#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=coinbase-exchange%2Fget-wrapped-asset#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "coinbase-exchange/get-wrapped-asset", "wrapped_asset_id": "CBETH"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('coinbase-exchange/get-wrapped-asset', {'wrapped_asset_id': 'CBETH'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("coinbase-exchange/get-wrapped-asset", {
  "wrapped_asset_id": "CBETH"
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
	result, err := c.Run(ctx, "coinbase-exchange/get-wrapped-asset", sandbase.Params{
		"wrapped_asset_id": "CBETH",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/coinbase-exchange/get-wrapped-asset` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `wrapped_asset_id` | string | yes | Wrapped asset id, e.g. `CBETH`. Case-insensitive. Pattern: ^[A-Za-z0-9]{1,20}$.  |

## Details

Returns supply metrics, annual percentage yield, and conversion rates for a specific Coinbase-wrapped asset. It requires a single wrapped asset identifier, such as CBETH, passed in the request.

### Use cases

- Calculate the current exchange ratio between a wrapped token like cbETH and its underlying native asset.
- Display real-time staking yield estimates and redemption wait times in portfolio trackers.
- Monitor circulating versus total token supply for liquidity and on-chain collateral risk management.
- Value wrapped asset balances in accounting systems based on the latest conversion rate.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/coinbase-exchange/get-wrapped-asset" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"wrapped_asset_id": "CBETH"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `wrapped_asset_id` | string | Yes | Wrapped asset id, e.g. `CBETH`. Case-insensitive. Pattern: ^[A-Za-z0-9]{1,20}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "apy": "0.026",
  "circulating_supply": "171456.445075513769498388",
  "conversion_rate": "1.146491448299568",
  "conversion_rate_now": "1.146491448299567979",
  "conversion_rate_url": "https://api.exchange.coinbase.com/wrapped-assets/CBETH/conversion-rate",
  "id": "CBETH",
  "observed_at_ms": 1797196851683,
  "redeem_time_estimate_days": "32.58",
  "source_url": "https://api.exchange.coinbase.com/wrapped-assets/CBETH",
  "total_supply": "373334.0782232124394134"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Identifier code of the wrapped asset, such as CBETH. |
| `apy` | Estimated annualized staking yield as a decimal string (for example, 0.026 represents 2.6%). |
| `conversion_rate` | Exchange rate of one unit of the wrapped asset to its underlying asset, formatted as a string. |
| `conversion_rate_now` | High-precision current exchange rate of the wrapped asset against the underlying asset. |
| `circulating_supply` | Current circulating supply of the wrapped asset expressed as an exact decimal string. |
| `total_supply` | Total supply of the wrapped asset including locked or uncirculated units. |
| `redeem_time_estimate_days` | Estimated duration in days required to complete an unwrap or redemption request. |
| `observed_at_ms` | Timestamp representing when these metrics were recorded, in Unix milliseconds. |

### Notes

- The `wrapped_asset_id` parameter is case-insensitive, accepts alphanumeric values up to 20 characters, and only supports assets officially wrapped by Coinbase (such as CBETH).
- Requesting an unsupported or non-wrapped asset ID will result in a not found error.
- To retrieve market pricing or trading volume for the wrapped asset against other currencies, use [coinbase-exchange/get-ticker](get-ticker.md) or [coinbase-exchange/get-product](get-product.md).
- Data comes from Coinbase Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/coinbase-exchange/get-wrapped-asset.json`](../../../catalog/models/coinbase-exchange/get-wrapped-asset.json) · Store page: https://www.sandbase.ai/model/coinbase-exchange/get-wrapped-asset
