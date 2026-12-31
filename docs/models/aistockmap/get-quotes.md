# Aistockmap Stock Quotes API: pricing, parameters and code examples

`aistockmap/get-quotes` · data API · Aistockmap · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/aistockmap.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aistockmap%2Fget-quotes#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use for current quotes of known codes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aistockmap%2Fget-quotes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aistockmap%2Fget-quotes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aistockmap/get-quotes", "codes": ["2330", "NVDA"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aistockmap/get-quotes', {'codes': ['2330', 'NVDA']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aistockmap/get-quotes", {
  "codes": [
    "2330",
    "NVDA"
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
	result, err := c.Run(ctx, "aistockmap/get-quotes", sandbase.Params{
		"codes": []any{"2330", "NVDA"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aistockmap/get-quotes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `codes` | array | yes | Codes.  |

## Details

This API returns the latest price, one-day percentage change, and trading volume for a batch of stock codes across Taiwan, US, Japan, and South Korea markets. It accepts a JSON object with an array of up to 50 ticker symbols. The response includes current quotes for matched symbols and flags any unpriced codes.

### Use cases

- Updating current market prices and daily trading volume on multi-asset watchlists.
- Tracking one-day percentage performance across mixed US and East Asian stock holdings.
- Populating live quote widgets for financial dashboards and market monitoring tools.
- Verifying symbol pricing availability before calling deeper historical endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aistockmap/get-quotes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"codes": ["2330", "NVDA"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `codes` | array<string> | Yes | Codes. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 2,
  "missing": [],
  "observed_at_ms": 1798477707470,
  "quotes": [
    {
      "change_1d_percent": 0,
      "code": "2330",
      "price": 2120,
      "url": "https://aistockmap.com/c/2330/",
      "volume": 18463792
    }
  ],
  "requested": [
    "2330"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of securities successfully priced in the response. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the quote data was observed. |
| `quotes[].code` | The ticker symbol or identifier of the security. |
| `quotes[].price` | The latest trading price of the stock. |
| `quotes[].change_1d_percent` | The one-day price change expressed as a percentage. |
| `quotes[].volume` | The cumulative trading share volume for the current trading day. |
| `quotes[].url` | The web page URL for the security on Aistockmap. |
| `requested[]` | Array of all ticker symbols provided in the input payload. |

### Notes

- Accepts a maximum of 50 codes per request across supported exchanges (TW, US, JP, KR).
- Codes that cannot be priced are returned in the `missing` array; the call only fails with a `not_found` error if none of the provided codes are valid.
- To retrieve historical day-by-day pricing rather than latest snapshot data, use [aistockmap/get-price-history](get-price-history.md).
- Data comes from Aistockmap and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aistockmap/get-quotes.json`](../../../catalog/models/aistockmap/get-quotes.json) · Store page: https://www.sandbase.ai/model/aistockmap/get-quotes
