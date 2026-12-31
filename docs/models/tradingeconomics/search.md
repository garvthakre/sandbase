# Trading Economics Symbol Search API: pricing, parameters and code examples

`tradingeconomics/search` · data API · Trading Economics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/trading-economics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tradingeconomics%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a phrase like 'us cpi' or 'nonfarm payrolls' to a page URL and symbol; then call get_indicator with the URL or get_indicator_history / get_market_history with the symbol.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tradingeconomics%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tradingeconomics%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tradingeconomics/search", "query": "nonfarm payrolls"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tradingeconomics/search', {'query': 'nonfarm payrolls'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tradingeconomics/search", {
  "query": "nonfarm payrolls"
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
	result, err := c.Run(ctx, "tradingeconomics/search", sandbase.Params{
		"query": "nonfarm payrolls",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tradingeconomics/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Zero-based page; use next_page from the previous call.  |
| `query` | string | yes | Free text, e.g. 'us cpi', 'nonfarm payrolls', 'brent'.  |
| `types` | string |  | Comma-separated hit types to restrict to, as the site names them: economic, commodity, forex, mkt, bond, idx. Omit for every type. Pattern: ^[a-z]+(,[a-z]+)*$.  |
| `per_page` | number |  | Per page.  |

## Details

This API performs free-text searches over Trading Economics economic indicators, countries, and market instruments. It takes a search string along with optional type filters and pagination parameters to return matching items. Each result includes metadata such as country, reporting frequency, measurement unit, the page URL, and the identifier symbol.

### Use cases

- Resolve common search terms like 'us cpi' or 'nonfarm payrolls' to their exact platform symbols.
- Retrieve canonical Trading Economics page URLs for specific national macroeconomic reports.
- Filter financial instrument searches to specific categories such as commodities, currencies, or bonds.
- Inspect measurement units and reporting frequencies for economic indicators across different countries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tradingeconomics/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "nonfarm payrolls"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Zero-based page; use next_page from the previous call. |
| `per_page` | number | No | Per page. |
| `query` | string | Yes | Free text, e.g. 'us cpi', 'nonfarm payrolls', 'brent'. |
| `types` | string | No | Comma-separated hit types to restrict to, as the site names them: economic, commodity, forex, mkt, bond, idx. Omit for every type. Pattern: ^[a-z]+(,[a-z]+)*$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "next_page": 1,
  "observed_at_ms": 1798478581653,
  "page": 0,
  "per_page": 15,
  "query": "nonfarm payrolls",
  "results": [
    {
      "category": "Non Farm Payrolls",
      "country": "United States",
      "currency": null,
      "frequency": "Monthly",
      "group": "Labour",
      "importance": 10302,
      "name": "United states non farm payrolls",
      "pretty_name": "United States Non Farm Payrolls",
      "raw_symbol": "nfp tch:te",
      "source": "u.s. bureau of labor statistics",
      "symbol": "nfp tch",
      "type": "economic",
      "unit": "Thousand",
      "url": "https://tradingeconomics.com/united-states/non-farm-payrolls"
    }
  ],
  "source_url": "https://brains.tradingeconomics.com/v2/search/all?q=nonfarm+payrolls&as=true&p=0&pp=15&t=te-ta&nofacets=true",
  "total_hits": 52
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].symbol` | The cleaned series or ticker symbol used to query historical time-series endpoints. |
| `results[].url` | The full canonical URL for the indicator or instrument on Trading Economics. |
| `results[].type` | The entity classification, such as 'economic', 'commodity', 'forex', or 'bond'. |
| `results[].country` | The sovereign nation or territory associated with the indicator. |
| `results[].category` | The specific metric classification, such as 'Non Farm Payrolls'. |
| `results[].frequency` | The reporting interval for the data series, such as 'Monthly' or 'Quarterly'. |
| `results[].unit` | The unit of measurement for the series values, such as 'Thousand'. |
| `results[].source` | The statistical agency or reporting organization that publishes the data. |
| `total_hits` | The total count of matching items found across all pages. |
| `next_page` | The zero-based page index to provide in the subsequent request, or null if no further results exist. |

### Notes

- Pagination is zero-based; supply the integer from `next_page` into the `page` request parameter to fetch the next batch.
- Use the `types` parameter with comma-separated values like `economic`, `commodity`, `forex`, `mkt`, `bond`, or `idx` to constrain search results.
- Pass `results[].symbol` to [tradingeconomics/get-indicator-history](get-indicator-history.md) for economic data or [tradingeconomics/get-market-history](get-market-history.md) for financial instruments.
- Pass `results[].url` to [tradingeconomics/get-indicator](get-indicator.md) to retrieve current figures and metadata for an economic series.
- Data comes from Trading Economics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tradingeconomics/search.json`](../../../catalog/models/tradingeconomics/search.json) · Store page: https://www.sandbase.ai/model/tradingeconomics/search
