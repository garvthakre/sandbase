# Aistockmap Search Companies API: pricing, parameters and code examples

`aistockmap/search-companies` · data API · Aistockmap · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/aistockmap.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aistockmap%2Fsearch-companies#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to resolve a company name or partial code into the exact code every other function needs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aistockmap%2Fsearch-companies#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aistockmap%2Fsearch-companies#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aistockmap/search-companies", "query": "wafer"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aistockmap/search-companies', {'query': 'wafer'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aistockmap/search-companies", {
  "query": "wafer"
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
	result, err := c.Run(ctx, "aistockmap/search-companies", sandbase.Params{
		"query": "wafer",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aistockmap/search-companies` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `query` | string | yes | Code prefix (2330, NVDA, 0066) or a case-insensitive substring of the site's company name (台積電, NVIDIA, 海力士).  |
| `market` | string |  | Restrict to one market. Defaults to all markets.  |

## Details

The Aistockmap Search Companies API searches the platform index to return matching equities and ETFs across Taiwan, US, Japan, and Korea markets. It accepts a search term such as a ticker prefix or name substring, with optional parameters to constrain results by market code and limit the match count. Use this endpoint to look up canonical ticker symbols required by downstream endpoints.

### Use cases

- Resolve user-entered company names in English or Chinese to precise market tickers.
- Autocompelte ticker symbols from numeric or alphabetic prefixes.
- Disambiguate matching company names by filtering for a specific market code.
- Locate the correct identifier before fetching data from [aistockmap/get-company](get-company.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aistockmap/search-companies" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "wafer"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `market` | string | No | Restrict to one market. Defaults to all markets. |
| `query` | string | Yes | Code prefix (2330, NVDA, 0066) or a case-insensitive substring of the site's company name (台積電, NVIDIA, 海力士). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "companies": [],
  "count": 0,
  "index_size": 3907,
  "market": null,
  "observed_at_ms": 1798474705690,
  "query": "wafer",
  "total_matches": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `companies` | An array containing company and ETF objects that match the specified search query. |
| `count` | The number of matching company records returned in the current response. |
| `index_size` | The total number of companies and ETFs indexed across all supported markets at the time of the request. |
| `market` | The market filter applied to the search query, or null if all markets were searched. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the query was evaluated against the index. |
| `query` | The search term, code prefix, or name substring evaluated by the query. |
| `total_matches` | The total count of matching records found across the index before applying limits. |

### Notes

- The query parameter accepts ticker prefixes (e.g., 2330, NVDA) or case-insensitive name substrings in English or Chinese.
- When a query produces no hits, `companies` returns an empty array, and both `count` and `total_matches` return 0.
- Use the identified ticker codes with [aistockmap/get-quotes](get-quotes.md) or [aistockmap/get-company](get-company.md) to retrieve pricing and company fundamentals.
- Data comes from Aistockmap and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aistockmap/search-companies.json`](../../../catalog/models/aistockmap/search-companies.json) · Store page: https://www.sandbase.ai/model/aistockmap/search-companies
