# US Treasury Daily Interest Rates Par Yield Curve API: pricing, parameters and code examples

`home-treasury/par-yield-curve` · data API · US Treasury Daily Interest Rates · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-treasury-daily-interest-rates.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=home-treasury%2Fpar-yield-curve#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Pull daily U.S. Treasury par yield curve rates for 1-month to 30-year maturities from 1990 to present. Filter curves by date, month, or year.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=home-treasury%2Fpar-yield-curve#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=home-treasury%2Fpar-yield-curve#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "home-treasury/par-yield-curve"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('home-treasury/par-yield-curve', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("home-treasury/par-yield-curve", {});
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
	result, err := c.Run(ctx, "home-treasury/par-yield-curve", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/home-treasury/par-yield-curve` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted home.treasury.gov interest-rates URL (TextView page, CSV download or XML feed) for the par yield curve (type daily_treasury_yield_curve); its type and month or year select the rows. A URL for another rate…  |
| `date` | string |  | One business day, YYYY-MM-DD. A weekend, holiday or unpublished day is not_found. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `year` | number |  | Every business day of one calendar year (about 250 rows).  |
| `month` | string |  | Every business day of one month, YYYY-MM. A month with no observations yet (or before the table starts) is an empty result. Pattern: ^[0-9]{4}-(0[1-9]\|1[0-2])$.  |

## Details

This API provides U.S. Treasury daily constant maturity par yield curve rates from 1990 to the present for maturities ranging from 1 month to 30 years. You can filter data by a specific business day, an entire month, or a calendar year using optional query parameters. Submitting an empty request body returns the single most recent business day's yield curve.

### Use cases

- Look up the 10-year Treasury par yield for a specific business day.
- Calculate the 2-year versus 10-year yield spread across business days in a given month.
- Download an entire year of daily multi-tenor yield curves to backtest bond portfolio performance.
- Retrieve the latest available yields across all tenors to evaluate current sovereign interest rate levels.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/home-treasury/par-yield-curve" \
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
| `url` | string | No | A pasted home.treasury.gov interest-rates URL (TextView page, CSV download or XML feed) for the par yield curve (type daily_treasury_yield_curve); its type and month or year select the rows. A URL for another rate table is invalid_input naming the function that serves it. |
| `year` | number | No | Every business day of one calendar year (about 250 rows). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Source: U.S. Department of the Treasury, home.treasury.gov Daily Treasury Rates. US government work in the public domain.",
  "count": 1,
  "observed_at_ms": 1798474908748,
  "records": [
    {
      "date": "2026-12-24",
      "month_1": 4.35,
      "month_1_5": 4.44,
      "month_2": 4.48,
      "month_3": 4.46,
      "month_4": 4.57,
      "month_6": 4.66,
      "year_1": 4.77,
      "year_10": 5.04,
      "year_2": 4.85,
      "year_20": 5.46,
      "year_3": 4.85,
      "year_30": 5.43,
      "year_5": 4.86,
      "year_7": 4.93
    }
  ],
  "selection": {
    "kind": "latest",
    "value": "2026-12-24"
  },
  "source_url": "https://home.treasury.gov/resource-center/data-chart-center/interest-rates/current-month/par-yield-curve/xml/current-month.xml",
  "table": "par_yield_curve"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of daily yield curve records included in the response. |
| `records[].date` | The business date of the published rates in YYYY-MM-DD format. |
| `records[].month_1` | The 1-month constant maturity par yield, expressed as an annual percentage. |
| `records[].year_2` | The 2-year constant maturity par yield, expressed as an annual percentage. |
| `records[].year_10` | The 10-year constant maturity par yield, expressed as an annual percentage. |
| `records[].year_30` | The 30-year constant maturity par yield, expressed as an annual percentage. |
| `selection.kind` | The selection criteria applied to the query, such as 'latest', 'date', 'month', or 'year'. |
| `selection.value` | The specific query value matched by the filter, such as a date string or year. |

### Notes

- Filter parameters include `date` (YYYY-MM-DD), `month` (YYYY-MM), or `year` (integer); requesting a weekend, holiday, or unrecorded date returns a not_found response.
- Months before historical tracking began or periods without published data return an empty `records` array.
- For inflation-adjusted rates, query [home-treasury/real-yield-curve](real-yield-curve.md), or retrieve short-term discount rates via [home-treasury/bill-rates](bill-rates.md).
- Data comes from US Treasury Daily Interest Rates and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/home-treasury/par-yield-curve.json`](../../../catalog/models/home-treasury/par-yield-curve.json) · Store page: https://www.sandbase.ai/model/home-treasury/par-yield-curve
