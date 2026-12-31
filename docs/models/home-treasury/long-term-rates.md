# US Treasury Daily Interest Rates Long-Term Yields API: pricing, parameters and code examples

`home-treasury/long-term-rates` · data API · US Treasury Daily Interest Rates · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-treasury-daily-interest-rates.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=home-treasury%2Flong-term-rates#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Long-term Treasury rates or the real long-term average on a day, a month or a year.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=home-treasury%2Flong-term-rates#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=home-treasury%2Flong-term-rates#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "home-treasury/long-term-rates"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('home-treasury/long-term-rates', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("home-treasury/long-term-rates", {});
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
	result, err := c.Run(ctx, "home-treasury/long-term-rates", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/home-treasury/long-term-rates` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted home.treasury.gov interest-rates URL (TextView page, CSV download or XML feed) for long-term rates (type daily_treasury_long_term_rate or daily_treasury_real_long_term); its type and month or year select the…  |
| `date` | string |  | One business day, YYYY-MM-DD. A weekend, holiday or unpublished day is not_found. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `year` | number |  | Every business day of one calendar year (about 250 rows).  |
| `month` | string |  | Every business day of one month, YYYY-MM. A month with no observations yet (or before the table starts) is an empty result. Pattern: ^[0-9]{4}-(0[1-9]\|1[0-2])$.  |

## Details

This API returns daily US Treasury long-term interest rates, including the long-term composite rate, the 20-year Constant Maturity Treasury (CMT) rate, and the real long-term average. Users can query data for a specific day using YYYY-MM-DD, a full month using YYYY-MM, an entire calendar year, or provide an official Treasury source URL. Omitting all parameters returns the rates for the most recently published business day.

### Use cases

- Tracking historical changes in the 20-year Constant Maturity Treasury rate across a calendar year.
- Extracting inflation-adjusted real long-term average yields for asset valuation and pension discounting models.
- Calculating the historical yield spread between the Treasury long-term composite rate and long-term corporate bonds.
- Retrieving the latest business day's long-term Treasury rates for daily financial market reporting.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/home-treasury/long-term-rates" \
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
| `url` | string | No | A pasted home.treasury.gov interest-rates URL (TextView page, CSV download or XML feed) for long-term rates (type daily_treasury_long_term_rate or daily_treasury_real_long_term); its type and month or year select the rows. A URL for another rate table is invalid_input naming the function that serves it. |
| `year` | number | No | Every business day of one calendar year (about 250 rows). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Source: U.S. Department of the Treasury, home.treasury.gov Daily Treasury Rates. US government work in the public domain.",
  "count": 1,
  "observed_at_ms": 1798474909006,
  "records": [
    {
      "date": "2026-12-24",
      "extrapolation_factor": null,
      "lt_composite": 5.41,
      "real_long_term_average": 3.28,
      "treasury_20_year": 5.46
    }
  ],
  "selection": {
    "kind": "latest",
    "value": "2026-12-24"
  },
  "source_url": "https://home.treasury.gov/resource-center/data-chart-center/interest-rates/current-month/long-term-rates/xml/current-month.xml",
  "table": "long_term_rates"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of daily observation records returned in the response. |
| `records[].date` | The business date of the rate observation in YYYY-MM-DD format. |
| `records[].extrapolation_factor` | The extrapolation factor applied to adjust long-term rates, or null if no adjustment factor was used. |
| `records[].lt_composite` | The unweighted average yield percentage for all outstanding Treasury bonds with remaining maturities of 20 years or more. |
| `records[].real_long_term_average` | The unweighted average real yield percentage for inflation-indexed Treasury bonds (TIPS) with remaining maturities of 10 years or more. |
| `records[].treasury_20_year` | The 20-year Constant Maturity Treasury (CMT) yield percentage. |
| `selection.kind` | The type of selector used for the query, such as 'latest', 'date', 'month', or 'year'. |
| `selection.value` | The parameter value matched for the query filter. |
| `table` | The name of the Treasury dataset returned, specifically 'long_term_rates'. |

### Notes

- Supplying a weekend, market holiday, or unpublished day for the `date` parameter returns a not_found error, whereas querying an empty or pre-historical `month` returns an empty records array.
- Query parameters must match expected formats: `date` requires YYYY-MM-DD, `month` requires YYYY-MM, and `year` requires a four-digit integer.
- For broader maturity profiles across nominal and inflation-indexed debt, see [home-treasury/par-yield-curve](par-yield-curve.md) and [home-treasury/real-yield-curve](real-yield-curve.md).
- Data comes from US Treasury Daily Interest Rates and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/home-treasury/long-term-rates.json`](../../../catalog/models/home-treasury/long-term-rates.json) · Store page: https://www.sandbase.ai/model/home-treasury/long-term-rates
