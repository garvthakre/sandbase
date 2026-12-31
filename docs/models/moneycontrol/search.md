# Moneycontrol Entity Search API: pricing, parameters and code examples

`moneycontrol/search` · data API · Moneycontrol · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/moneycontrol.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=moneycontrol%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

First step: resolve a company or fund name to its Moneycontrol id.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=moneycontrol%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=moneycontrol%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "moneycontrol/search", "query": "reliance"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('moneycontrol/search', {'query': 'reliance'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("moneycontrol/search", {
  "query": "reliance"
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
	result, err := c.Run(ctx, "moneycontrol/search", sandbase.Params{
		"query": "reliance",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/moneycontrol/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `kind` | string |  | Kind.  |
| `limit` | number |  | Limit.  |
| `query` | string | yes | Company, ticker or fund name, e.g. `reliance`, `TCS`, `parag parikh flexi`.  |

## Details

The Moneycontrol Search API looks up Indian listed stocks and mutual fund schemes matching a text fragment. It takes a search string along with an optional asset category and result limit. Responses return metadata including identifiers required by downstream quote and financial endpoints.

### Use cases

- Look up a stock's Moneycontrol identifier from a ticker symbol or partial company name.
- Resolve a mutual fund scheme name to its ISIN code before requesting scheme details.
- Build auto-complete search inputs for Indian equities and mutual funds.
- Map corporate names to standardized industry categories and market capitalization figures.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/moneycontrol/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "reliance"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `kind` | string | No | Kind. |
| `limit` | number | No | Limit. |
| `query` | string | Yes | Company, ticker or fund name, e.g. `reliance`, `TCS`, `parag parikh flexi`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 7,
  "kind": "stock",
  "observed_at_ms": 1798474616559,
  "query": "reliance",
  "results": [
    {
      "category": "Oil & Gas",
      "display_id": "RI",
      "id": "RI",
      "isin": null,
      "kind": "stock",
      "market_cap_inr": 16650435643548.8,
      "name": "Reliance Industries",
      "short_name": "Reliance",
      "source_url": "https://www.moneycontrol.com/india/stockpricequote/refineries/relianceindustries/RI"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of matching items returned in the current response. |
| `kind` | Asset classification used for the search, such as "stock". |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the search was processed. |
| `query` | Text string used to perform the lookup. |
| `results[].id` | Moneycontrol identifier (sc_id) for stocks or exchange symbol. |
| `results[].display_id` | Ticker or short identifier displayed on Moneycontrol for the asset. |
| `results[].name` | Full registered name of the company or mutual fund scheme. |
| `results[].category` | Industry sector or fund category associated with the asset. |
| `results[].market_cap_inr` | Company market capitalization expressed in Indian Rupees (INR). |
| `results[].source_url` | Canonical web page URL for the instrument on Moneycontrol. |

### Notes

- An empty `results` array is a standard response when no matching stocks or funds exist for the given query.
- Stock searches provide the `sc_id` (`id`) needed to query [moneycontrol/get-stock-quote](get-stock-quote.md) and [moneycontrol/get-stock-financials](get-stock-financials.md).
- Mutual fund searches return the scheme ISIN required by [moneycontrol/get-mutual-fund](get-mutual-fund.md).
- Results can be restricted using the `limit` integer and filtered by asset type using the `kind` parameter.
- Data comes from Moneycontrol and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/moneycontrol/search.json`](../../../catalog/models/moneycontrol/search.json) · Store page: https://www.sandbase.ai/model/moneycontrol/search
