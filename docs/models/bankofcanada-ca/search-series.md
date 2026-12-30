# Bank of Canada Search Series API: pricing, parameters and code examples

`bankofcanada-ca/search-series` · data API · Bank of Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bank-of-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bankofcanada-ca%2Fsearch-series#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search the Bank of Canada Valet catalogue by keyword. Retrieve series identifiers, descriptions, and observation endpoints filtered by query and kind.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bankofcanada-ca%2Fsearch-series#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bankofcanada-ca%2Fsearch-series#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bankofcanada-ca/search-series", "query": "overnight rate"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bankofcanada-ca/search-series', {'query': 'overnight rate'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bankofcanada-ca/search-series", {
  "query": "overnight rate"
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
	result, err := c.Run(ctx, "bankofcanada-ca/search-series", sandbase.Params{
		"query": "overnight rate",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bankofcanada-ca/search-series` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `kind` | string |  | Default all.  |
| `limit` | number |  | Default 20.  |
| `query` | string | yes | Words that must all appear, e.g. "overnight rate" or "10-year bond".  |

## Details

This API searches the Bank of Canada Valet catalogue of economic series and groups by matching keywords in names, labels, and descriptions. It returns ranked matches along with series identifiers, descriptions, and direct observation endpoints. The request requires a search query and optionally accepts filters for entity kind and result limits.

### Use cases

- Locate the exact series identifier for benchmark rates like CORRA or the policy overnight rate before querying observations.
- Discover available inflation and Consumer Price Index (CPI) metrics across sub-categories and calculation methodologies.
- Find currency exchange rate and commodity price series codes for financial data ingestion pipelines.
- Search for bond yield or auction group identifiers to query multiple related series together.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bankofcanada-ca/search-series" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "overnight rate"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `kind` | string | No | Default all. |
| `limit` | number | No | Default 20. |
| `query` | string | Yes | Words that must all appear, e.g. "overnight rate" or "10-year bond". |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Source: Bank of Canada",
  "kind": "all",
  "match_count": 51,
  "observed_at_ms": 1798474918502,
  "query": "overnight rate",
  "results": [
    {
      "description": "Also called the policy interest rate, the average rate that the Bank of Canada wants to see in the market for overnight money market financing. (V39079)",
      "kind": "series",
      "label": "Target for the overnight rate",
      "name": "B114039",
      "observations_url": "https://www.bankofcanada.ca/valet/observations/B114039/json",
      "valet_url": "https://www.bankofcanada.ca/valet/series/B114039/json"
    }
  ],
  "returned": 20,
  "source_url": "https://www.bankofcanada.ca/valet/lists/series/json",
  "terms_url": "https://www.bankofcanada.ca/terms/",
  "total_groups": 2660,
  "total_series": 16503
}
```

### Response fields

| Field | Meaning |
|---|---|
| `match_count` | Total number of series or groups that match the search query across the catalogue. |
| `returned` | Number of result items returned in the current response payload. |
| `results[].name` | Unique series or group identifier used to query data from Bank of Canada endpoints. |
| `results[].label` | Display title describing the series or group. |
| `results[].description` | Detailed description of the metric, including related series codes or measurement notes. |
| `results[].kind` | Type of catalogue entry, such as 'series' or 'group'. |
| `results[].observations_url` | Direct URL to fetch raw observation data for the series in JSON format. |
| `results[].valet_url` | Direct URL to fetch series metadata from the Bank of Canada Valet API. |
| `total_series` | Total number of series indexed in the catalogue at the time of the request. |

### Notes

- All words provided in the `query` parameter must appear in the name, label, or description for an item to match.
- By default, the endpoint returns up to 20 matches across both series and groups; use `limit` to adjust the count or `kind` to restrict results to `series` or `group`.
- Pass the returned `results[].name` values into [bankofcanada-ca/observations](observations.md) to retrieve time series data points, or into [bankofcanada-ca/describe-series](describe-series.md) for full series metadata.
- Data comes from Bank of Canada and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bankofcanada-ca/search-series.json`](../../../catalog/models/bankofcanada-ca/search-series.json) · Store page: https://www.sandbase.ai/model/bankofcanada-ca/search-series
