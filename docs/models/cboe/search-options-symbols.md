# Cboe Search Options Symbols API: pricing, parameters and code examples

`cboe/search-options-symbols` · data API · Cboe · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cboe.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cboe%2Fsearch-options-symbols#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Looking up whether an equity, ETF, or index has Cboe-listed options, along with its Designated Primary Market-Maker (DPM), trading post/station, and Global Trading Hours DPM.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cboe%2Fsearch-options-symbols#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cboe%2Fsearch-options-symbols#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cboe/search-options-symbols", "query": "VIX"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cboe/search-options-symbols', {'query': 'VIX'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cboe/search-options-symbols", {
  "query": "VIX"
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
	result, err := c.Run(ctx, "cboe/search-options-symbols", sandbase.Params{
		"query": "VIX",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cboe/search-options-symbols` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum matching symbols to return (default 20, max 100).  |
| `query` | string | yes | Ticker symbol or company name substring (e.g. 'AAPL', 'VIX', 'SPX', 'NVDA').  |

## Details

The Cboe Search Options Symbols API searches the Cboe Equity & Index Options Symbol Directory by ticker or company name. It returns a list of matching options symbols alongside their exchange trading details, including market-maker assignments and floor locations. Requests accept a text query string and an optional result limit.

### Use cases

- Verify whether a specific stock, ETF, or index has active options listed on Cboe exchanges.
- Map an underlying ticker symbol to its official company or product name.
- Identify the Designated Primary Market-Maker (DPM) assigned to oversee trading in a given option.
- Locate the physical trading post and station assigned to an options symbol on the exchange floor.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cboe/search-options-symbols" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "VIX"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum matching symbols to return (default 20, max 100). |
| `query` | string | Yes | Ticker symbol or company name substring (e.g. 'AAPL', 'VIX', 'SPX', 'NVDA'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "company_name": "CBOE Volatility Index",
      "dpm_name": null,
      "gth_dpm": null,
      "post_station": "9/1",
      "symbol": "VIX"
    }
  ],
  "query": "VIX",
  "total_matches": 10
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items` | An array containing matching symbol records returned for the query. |
| `items[].symbol` | The root ticker symbol for the options contract or underlying product. |
| `items[].company_name` | The full name of the company, fund, or index underlying the options. |
| `items[].dpm_name` | The firm acting as the Designated Primary Market-Maker for regular trading hours, or null if unassigned. |
| `items[].gth_dpm` | The firm serving as the Designated Primary Market-Maker during Global Trading Hours, or null if unassigned. |
| `items[].post_station` | The exchange trading floor post and station identifiers, formatted as 'post/station'. |
| `query` | The search substring submitted in the request. |
| `total_matches` | The total count of matching symbols found across the directory. |

### Notes

- The 'limit' parameter controls the number of returned items up to a maximum of 100, defaulting to 20 if omitted.
- The 'query' string performs a substring match against both ticker symbols and company names.
- Market-maker fields ('dpm_name' and 'gth_dpm') return null when an options product does not have an assigned DPM.
- For historical index pricing once a symbol is identified, use [cboe/get-index-history](get-index-history.md).
- Data comes from Cboe and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cboe/search-options-symbols.json`](../../../catalog/models/cboe/search-options-symbols.json) · Store page: https://www.sandbase.ai/model/cboe/search-options-symbols
