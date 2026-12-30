# US Treasury Daily Interest Rates Real Yield Curve API: pricing, parameters and code examples

`home-treasury/real-yield-curve` · data API · US Treasury Daily Interest Rates · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-treasury-daily-interest-rates.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=home-treasury%2Freal-yield-curve#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Get U.S. Treasury daily par real yield curve rates for 5 to 30-year maturities. Query TIPS yields by date, month, year, or Treasury URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=home-treasury%2Freal-yield-curve#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=home-treasury%2Freal-yield-curve#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "home-treasury/real-yield-curve"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('home-treasury/real-yield-curve', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("home-treasury/real-yield-curve", {});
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
	result, err := c.Run(ctx, "home-treasury/real-yield-curve", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/home-treasury/real-yield-curve` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted home.treasury.gov interest-rates URL (TextView page, CSV download or XML feed) for the real yield curve (type daily_treasury_real_yield_curve); its type and month or year select the rows. A URL for another…  |
| `date` | string |  | One business day, YYYY-MM-DD. A weekend, holiday or unpublished day is not_found. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `year` | number |  | Every business day of one calendar year (about 250 rows).  |
| `month` | string |  | Every business day of one month, YYYY-MM. A month with no observations yet (or before the table starts) is an empty result. Pattern: ^[0-9]{4}-(0[1-9]\|1[0-2])$.  |

## Details

This API provides U.S. Treasury daily par real yield curve rates (TIPS yields) for maturities from 5 to 30 years, dating back to 2003. Users can query real yields by a specific date, a full calendar month, a year, or a direct U.S. Treasury URL; querying with no parameters returns the latest available business day.

### Use cases

- Retrieve the current 10-year TIPS par real yield to gauge market-implied real borrowing costs.
- Pull historical real yield series across a full calendar year to evaluate annual real interest rate movements.
- Compare inflation-indexed yields against nominal benchmarks by combining this feed with nominal curve data.
- Download an entire month of daily par real rates for bond portfolio valuation and risk modeling.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/home-treasury/real-yield-curve" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | One business day, YYYY-MM-DD. A weekend, holiday or unpublished day is not_found. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `month` | string | No | Every business day of one month, YYYY-MM. A month with no observations yet (or before the table starts) is an empty result. Pattern: ^[0-9]{4}-(0[1-9]/1[0-2])$. |
| `url` | string | No | A pasted home.treasury.gov interest-rates URL (TextView page, CSV download or XML feed) for the real yield curve (type daily_treasury_real_yield_curve); its type and month or year select the rows. A URL for another rate table is invalid_input naming the function that serves it. |
| `year` | number | No | Every business day of one calendar year (about 250 rows). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Source: U.S. Department of the Treasury, home.treasury.gov Daily Treasury Rates. US government work in the public domain.",
  "count": 1,
  "observed_at_ms": 1798474909626,
  "records": [
    {
      "date": "2026-12-24",
      "year_10": 2.87,
      "year_20": 3.13,
      "year_30": 3.27,
      "year_5": 2.7,
      "year_7": 2.77
    }
  ],
  "selection": {
    "kind": "latest",
    "value": "2026-12-24"
  },
  "source_url": "https://home.treasury.gov/resource-center/data-chart-center/interest-rates/current-month/par-real-yield-curve/xml/current-month.xml",
  "table": "real_yield_curve"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of observation records returned in the response. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the data snapshot was captured. |
| `records[].date` | The observation date for the real yield rates, formatted as YYYY-MM-DD. |
| `records[].year_5` | The 5-year par real yield rate expressed as a percentage. |
| `records[].year_7` | The 7-year par real yield rate expressed as a percentage. |
| `records[].year_10` | The 10-year par real yield rate expressed as a percentage. |
| `records[].year_20` | The 20-year par real yield rate expressed as a percentage. |
| `records[].year_30` | The 30-year par real yield rate expressed as a percentage. |
| `selection.kind` | The method or parameter type used to select the data, such as 'latest'. |
| `selection.value` | The specific query value or date resolved for the returned selection. |

### Notes

- Querying a specific 'date' must use the YYYY-MM-DD format, where weekends, holidays, or unpublished dates return a not_found response.
- The 'month' parameter requires YYYY-MM format, while 'year' requires a 4-digit integer; months with no recorded observations return an empty result list.
- Supplying a 'url' parameter requires an official home.treasury.gov daily_treasury_real_yield_curve URL; URLs for other rate types trigger an invalid_input error.
- For standard nominal yields across maturities rather than inflation-indexed rates, use [home-treasury/par-yield-curve](par-yield-curve.md).
- Data comes from US Treasury Daily Interest Rates and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/home-treasury/real-yield-curve.json`](../../../catalog/models/home-treasury/real-yield-curve.json) · Store page: https://www.sandbase.ai/model/home-treasury/real-yield-curve
