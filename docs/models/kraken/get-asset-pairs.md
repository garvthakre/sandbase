# Kraken Tradable Asset Pairs API: pricing, parameters and code examples

`kraken/get-asset-pairs` · data API · Kraken · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kraken.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kraken%2Fget-asset-pairs#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering tradable crypto pairs, minimum order sizes, tick sizes, leverage options, or fee schedules on Kraken.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kraken%2Fget-asset-pairs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kraken%2Fget-asset-pairs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kraken/get-asset-pairs", "pair": "XBTUSD"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kraken/get-asset-pairs', {'pair': 'XBTUSD'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kraken/get-asset-pairs", {
  "pair": "XBTUSD"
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
	result, err := c.Run(ctx, "kraken/get-asset-pairs", sandbase.Params{
		"pair": "XBTUSD",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kraken/get-asset-pairs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `pair` | string |  | Optional comma-separated pair codes to fetch (e.g. XBTUSD or XBTUSD,ETHUSD).  |
| `limit` | number |  | Maximum number of pairs to return (default 50, max 500).  |
| `quote` | string |  | Optional quote currency filter applied client-side (e.g. USD, ZUSD, EUR, USDT).  |
| `status` | string |  | Optional pair status filter (e.g. online, cancel_only, post_only).  |

## Details

Returns trading rules and configuration metadata for Kraken spot asset pairs, including order minimums, price precision, available leverage, and fee structures. Requests can be filtered by specific pair symbols, quote currencies, trading status, and result counts.

### Use cases

- Validate minimum order sizes and minimum order costs before submitting spot trades.
- Format order prices and lot sizes to match required decimal precision and tick size constraints.
- Discover available leverage ratios for margin trading across supported currency pairs.
- Map WebSocket channel pair names and alternate symbols to internal Kraken asset identifiers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kraken/get-asset-pairs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"pair": "XBTUSD"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of pairs to return (default 50, max 500). |
| `pair` | string | No | Optional comma-separated pair codes to fetch (e.g. XBTUSD or XBTUSD,ETHUSD). |
| `quote` | string | No | Optional quote currency filter applied client-side (e.g. USD, ZUSD, EUR, USDT). |
| `status` | string | No | Optional pair status filter (e.g. online, cancel_only, post_only). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "pairs": [
    {
      "altname": "XBTUSD",
      "base": "XXBT",
      "cost_decimals": 5,
      "costmin": "0.5",
      "fee_volume_currency": "ZUSD",
      "fees": [],
      "fees_maker": [],
      "leverage_buy": [
        2
      ],
      "leverage_sell": [
        2
      ],
      "lot_decimals": 8,
      "margin_call": 80,
      "margin_stop": 40,
      "ordermin": "0.00006",
      "pair": "XXBTZUSD",
      "pair_decimals": 1,
      "quote": "ZUSD",
      "status": "online",
      "tick_size": "0.1",
      "wsname": "XBT/USD"
    }
  ],
  "source_url": "https://api.kraken.com/0/public/AssetPairs?pair=XBTUSD",
  "total_matched": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `pairs[].altname` | Common market symbol for the pair, such as XBTUSD. |
| `pairs[].base` | Internal asset identifier for the base currency. |
| `pairs[].quote` | Internal asset identifier for the quote currency. |
| `pairs[].status` | Operational trading status of the pair, such as online, cancel_only, or post_only. |
| `pairs[].ordermin` | Minimum allowable order volume in the base currency, expressed as a numeric string. |
| `pairs[].costmin` | Minimum total order cost in the quote currency, expressed as a numeric string. |
| `pairs[].tick_size` | Smallest valid price increment for order placement, formatted as a decimal string. |
| `pairs[].leverage_buy[]` | Available leverage multiplier integers for buy and long margin positions. |
| `total_matched` | Total count of trading pairs matching the query filters. |

### Notes

- The pair parameter supports either a single pair code or multiple comma-separated symbols (such as XBTUSD,ETHUSD).
- The limit parameter defaults to 50 and caps at 500 pairs per response.
- To look up metadata for individual currencies rather than trading pairs, use [kraken/get-assets](get-assets.md).
- For live market prices and 24-hour volume statistics on these pairs, use [kraken/get-ticker](get-ticker.md).
- Data comes from Kraken and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kraken/get-asset-pairs.json`](../../../catalog/models/kraken/get-asset-pairs.json) · Store page: https://www.sandbase.ai/model/kraken/get-asset-pairs
