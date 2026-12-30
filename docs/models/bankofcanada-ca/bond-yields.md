# Bank of Canada Bond Yields API: pricing, parameters and code examples

`bankofcanada-ca/bond-yields` · data API · Bank of Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bank-of-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bankofcanada-ca%2Fbond-yields#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull Canadian benchmark bond yields across maturities. Filter government yield curves by date, date ranges, recent observation counts, or bond terms.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bankofcanada-ca%2Fbond-yields#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bankofcanada-ca%2Fbond-yields#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bankofcanada-ca/bond-yields"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bankofcanada-ca/bond-yields', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bankofcanada-ca/bond-yields", {});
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
	result, err := c.Run(ctx, "bankofcanada-ca/bond-yields", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bankofcanada-ca/bond-yields` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | One day, YYYY-MM-DD. Weekends and holidays have no yields (not_found). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `terms` | array |  | Terms to return. Default: all seven.  |
| `recent` | number |  | The latest N observations per series instead of a date or range.  |
| `end_date` | string |  | Range end, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `start_date` | string |  | Range start, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API returns Government of Canada benchmark bond yields across various maturities, including 2, 3, 5, 7, 10-year, long-term, and Real Return bonds. It accepts parameters to query specific dates, date ranges, recent observation counts, or a subset of bond terms. If no parameters are provided, it returns the most recent business day's yields for all terms.

### Use cases

- Track the latest Canadian sovereign yield curve for fixed-income valuation.
- Analyze historical movements in 10-year Canadian benchmark bond yields over a specific date range.
- Retrieve the last N business days of yields to monitor short-term interest rate volatility.
- Calculate credit spreads between corporate bonds and Canadian government benchmark issues.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bankofcanada-ca/bond-yields" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | One day, YYYY-MM-DD. Weekends and holidays have no yields (not_found). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `end_date` | string | No | Range end, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `recent` | number | No | The latest N observations per series instead of a date or range. |
| `start_date` | string | No | Range start, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `terms` | array<string> | No | Terms to return. Default: all seven. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Source: Bank of Canada",
  "latest_date": "2026-12-24",
  "observed_at_ms": 1798474914971,
  "source_url": "https://www.bankofcanada.ca/valet/observations/group/bond_yields_benchmark/json?recent=1",
  "terms_url": "https://www.bankofcanada.ca/terms/",
  "yield_count": 7,
  "yields": [
    {
      "date": "2026-12-24",
      "label": "Benchmark bond yield, 2-year",
      "series": "BD.CDN.2YR.DQ.YLD",
      "term": "2y",
      "yield_percent": 3.24
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `latest_date` | The most recent date for which bond yield data is included in the response, formatted as YYYY-MM-DD. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the dataset was retrieved or recorded. |
| `yield_count` | The total number of yield observation records returned in the yields array. |
| `yields[].date` | The observation date for the specific benchmark yield, formatted as YYYY-MM-DD. |
| `yields[].label` | The human-readable description of the bond maturity or series. |
| `yields[].series` | The Bank of Canada series identifier corresponding to the benchmark bond. |
| `yields[].term` | The maturity identifier for the bond, such as '2y', '3y', or '5y'. |
| `yields[].yield_percent` | The benchmark bond yield expressed as an annual percentage. |

### Notes

- Date parameters ('date', 'start_date', 'end_date') must follow the 'YYYY-MM-DD' format; queries falling on weekends or statutory holidays will return no data.
- The 'recent' parameter takes an integer to retrieve the latest N observations per series instead of specifying explicit dates.
- To look up metadata or series definitions, use [bankofcanada-ca/describe-series](describe-series.md) or [bankofcanada-ca/search-series](search-series.md).
- Data comes from Bank of Canada and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bankofcanada-ca/bond-yields.json`](../../../catalog/models/bankofcanada-ca/bond-yields.json) · Store page: https://www.sandbase.ai/model/bankofcanada-ca/bond-yields
