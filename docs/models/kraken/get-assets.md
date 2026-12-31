# Kraken Asset Details API: pricing, parameters and code examples

`kraken/get-assets` · data API · Kraken · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kraken.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kraken%2Fget-assets#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking asset codes, display precision, collateral valuation, or margin rates on Kraken.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kraken%2Fget-assets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kraken%2Fget-assets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kraken/get-assets", "asset": "XBT,ETH"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kraken/get-assets', {'asset': 'XBT,ETH'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kraken/get-assets", {
  "asset": "XBT,ETH"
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
	result, err := c.Run(ctx, "kraken/get-assets", sandbase.Params{
		"asset": "XBT,ETH",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kraken/get-assets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `asset` | string |  | Optional comma-separated asset codes (e.g. XBT,ETH,USD,SOL).  |
| `limit` | number |  | Maximum number of assets to return (default 50, max 500).  |
| `status` | string |  | Optional status filter (e.g. enabled, deposit_only, withdrawal_only).  |

## Details

Returns specifications for supported cryptocurrencies and fiat currencies on Kraken, including asset identifiers, precision limits, collateral factors, and status. It accepts optional filters for specific asset symbols, availability status, and result count limits.

### Use cases

- Map standard ticker symbols to Kraken internal asset codes like XXBT and XETH.
- Retrieve storage precision and recommended display decimal places for wallet or exchange interfaces.
- Determine margin trading borrowing fees and collateral multipliers for portfolio valuation.
- Check whether an asset's operations are enabled, deposit-only, or withdrawal-only.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kraken/get-assets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asset": "XBT,ETH"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asset` | string | No | Optional comma-separated asset codes (e.g. XBT,ETH,USD,SOL). |
| `limit` | number | No | Maximum number of assets to return (default 50, max 500). |
| `status` | string | No | Optional status filter (e.g. enabled, deposit_only, withdrawal_only). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "assets": [
    {
      "aclass": "currency",
      "altname": "ETH",
      "code": "XETH",
      "collateral_value": 0.99,
      "decimals": 10,
      "display_decimals": 5,
      "margin_rate": 0.02,
      "status": "enabled"
    }
  ],
  "source_url": "https://api.kraken.com/0/public/Assets?asset=XBT%2CETH",
  "total_matched": 2
}
```

### Response fields

| Field | Meaning |
|---|---|
| `assets[]` | List of asset records matching the query parameters. |
| `assets[].aclass` | The asset class category, such as currency. |
| `assets[].altname` | Standard or common alternate symbol for the asset, such as ETH or XBT. |
| `assets[].code` | Kraken internal asset identifier, such as XETH or XXBT. |
| `assets[].collateral_value` | Collateral valuation multiplier applied to the asset for margin calculations, expressed as a decimal. |
| `assets[].decimals` | Number of decimal places used for balance accounting and precision. |
| `assets[].display_decimals` | Recommended number of decimal places for displaying values in user interfaces. |
| `assets[].margin_rate` | Interest or margin borrowing rate associated with the asset. |
| `assets[].status` | Operational state of the asset, such as enabled, deposit_only, or withdrawal_only. |
| `total_matched` | Count of assets matching the provided request filters. |

### Notes

- Multiple symbols can be queried simultaneously using a comma-separated string in the asset parameter (e.g., XBT,ETH).
- The limit parameter defaults to 50 assets and supports a maximum value of 500.
- To retrieve tradable market pairs built from these assets, query [kraken/get-asset-pairs](get-asset-pairs.md).
- Data comes from Kraken and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kraken/get-assets.json`](../../../catalog/models/kraken/get-assets.json) · Store page: https://www.sandbase.ai/model/kraken/get-assets
