# Aistockmap Get Market Indices API: pricing, parameters and code examples

`aistockmap/get-market-indices` · data API · Aistockmap · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/aistockmap.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aistockmap%2Fget-market-indices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use for a one-call market overview.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aistockmap%2Fget-market-indices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aistockmap%2Fget-market-indices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aistockmap/get-market-indices"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aistockmap/get-market-indices', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aistockmap/get-market-indices", {});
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
	result, err := c.Run(ctx, "aistockmap/get-market-indices", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aistockmap/get-market-indices` with the body above minus `model`.

## Details

This API returns a market overview snapshot covering major benchmarks, index futures, commodities, currencies, and select ADRs. It provides formatted prices, absolute changes, percentage moves, and trading session states for each index. The endpoint requires no request parameters.

### Use cases

- Rendering a top-level market ticker or dashboard overview of global indices.
- Checking the trading session status across Taiwanese, US, and international markets.
- Monitoring broad macro indicators such as volatility, crude oil, and currency rates.
- Benchmarking specific portfolio equity movements against broad market performance.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aistockmap/get-market-indices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "indices": [
    {
      "alt_label": null,
      "change": "-169.68",
      "close_only": true,
      "is_futures": false,
      "is_proxy": null,
      "is_vix": null,
      "name": "台灣加權",
      "percent": "-0.45%",
      "proxy_label": null,
      "proxy_percent": null,
      "raw_change": -169.6800000000003,
      "session": "closed",
      "trade_date": "2026-12-28",
      "value": "37,870.34"
    }
  ],
  "observed_at_ms": 1798474690390,
  "url": "https://aistockmap.com/api/market-indices"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of index records returned in the response. |
| `indices[].name` | The display name of the market index, commodity, or benchmark asset. |
| `indices[].value` | The current index level or asset price as a formatted string with comma separators. |
| `indices[].change` | The price movement relative to the previous close, formatted as a string. |
| `indices[].raw_change` | The unformatted numeric change value for programmatic calculations. |
| `indices[].percent` | The percentage change relative to the previous close, formatted with a percent symbol. |
| `indices[].session` | The current trading session state, such as "regular" or "closed". |
| `indices[].trade_date` | The date of the trading session in YYYY-MM-DD format, or null if the session is ongoing. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the snapshot was recorded. |

### Notes

- This endpoint takes no query or body parameters and returns a static snapshot of all tracked indices.
- Display values such as `value`, `change`, and `percent` are returned as pre-formatted strings, while `raw_change` is provided as a floating-point number.
- Metadata fields like `trade_date`, `alt_label`, and proxy flags may return `null` depending on asset type and market operating hours.
- To retrieve individual stock prices instead of market-wide indices, use [aistockmap/get-quotes](get-quotes.md).
- Data comes from Aistockmap and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aistockmap/get-market-indices.json`](../../../catalog/models/aistockmap/get-market-indices.json) · Store page: https://www.sandbase.ai/model/aistockmap/get-market-indices
