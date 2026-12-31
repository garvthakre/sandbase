# US Treasury Daily Interest Rates Bill Yields API: pricing, parameters and code examples

`home-treasury/bill-rates` · data API · US Treasury Daily Interest Rates · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-treasury-daily-interest-rates.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=home-treasury%2Fbill-rates#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Pull daily U.S. Treasury bill yields, bank discount rates, and CUSIPs for 4-week to 52-week tenors by date, month, calendar year, or Treasury URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=home-treasury%2Fbill-rates#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=home-treasury%2Fbill-rates#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "home-treasury/bill-rates"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('home-treasury/bill-rates', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("home-treasury/bill-rates", {});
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
	result, err := c.Run(ctx, "home-treasury/bill-rates", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/home-treasury/bill-rates` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted home.treasury.gov interest-rates URL (TextView page, CSV download or XML feed) for bill rates (type daily_treasury_bill_rates); its type and month or year select the rows. A URL for another rate table is…  |
| `date` | string |  | One business day, YYYY-MM-DD. A weekend, holiday or unpublished day is not_found. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `year` | number |  | Every business day of one calendar year (about 250 rows).  |
| `month` | string |  | Every business day of one month, YYYY-MM. A month with no observations yet (or before the table starts) is an empty result. Pattern: ^[0-9]{4}-(0[1-9]\|1[0-2])$.  |

## Details

This API returns daily U.S. Treasury Bill closing rates, including bank discount and coupon equivalent yields across tenors from 4 to 52 weeks, alongside maturity dates and CUSIP identifiers. Users can query data for a specific day, a full calendar month, a full calendar year, or paste an official U.S. Treasury URL. Omitting all parameters returns the latest available business day.

### Use cases

- Looking up the 13-week or 26-week Treasury bill benchmark yield for a specific business day.
- Exporting a full calendar year of daily discount and investment rates for fixed-income valuation models.
- Verifying the CUSIP and maturity date of a specific bill tenor quoted on a historical settlement date.
- Tracking monthly movement in short-term government cash yields for liquidity portfolio reporting.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/home-treasury/bill-rates" \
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
| `url` | string | No | A pasted home.treasury.gov interest-rates URL (TextView page, CSV download or XML feed) for bill rates (type daily_treasury_bill_rates); its type and month or year select the rows. A URL for another rate table is invalid_input naming the function that serves it. |
| `year` | number | No | Every business day of one calendar year (about 250 rows). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Source: U.S. Department of the Treasury, home.treasury.gov Daily Treasury Rates. US government work in the public domain.",
  "count": 1,
  "observed_at_ms": 1798474908946,
  "records": [
    {
      "bills": [
        {
          "bank_discount": 4.16,
          "coupon_equivalent": 4.23,
          "cusip": "912797WR4",
          "maturity_date": "2027-01-26",
          "weeks": 4
        }
      ],
      "date": "2026-12-24",
      "market_note": null
    }
  ],
  "selection": {
    "kind": "latest",
    "value": "2026-12-24"
  },
  "source_url": "https://home.treasury.gov/resource-center/data-chart-center/interest-rates/current-month/bill-rates/xml/current-month.xml",
  "table": "bill_rates"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of daily record entries returned in the current response. |
| `records[].date` | The observation date for the quoted rates in YYYY-MM-DD format. |
| `records[].market_note` | Any official commentary or operational note associated with that trading day's market. |
| `records[].bills[].weeks` | The maturity tenor of the Treasury bill expressed as an integer number of weeks. |
| `records[].bills[].bank_discount` | The closing bank discount yield percentage. |
| `records[].bills[].coupon_equivalent` | The bond-equivalent or investment yield percentage calculated for the bill. |
| `records[].bills[].cusip` | The nine-character alphanumeric CUSIP identifier assigned to the quoted security. |
| `records[].bills[].maturity_date` | The final maturity date of the specific bill issue in YYYY-MM-DD format. |
| `selection.kind` | The filter type applied to retrieve the data, such as 'latest', 'date', 'month', or 'year'. |

### Notes

- Querying a weekend, federal holiday, or unpublished date returns a not_found error, whereas querying a month with no published records returns an empty array.
- Target dates require YYYY-MM-DD format, months require YYYY-MM, and years require a four-digit integer returning roughly 250 business days.
- Supplied URLs must point to Treasury daily_treasury_bill_rates resources; URLs pointing to other tables will return an invalid_input error.
- For coupon-bearing longer-term maturities, query [home-treasury/par-yield-curve](par-yield-curve.md) or [home-treasury/long-term-rates](long-term-rates.md).
- Data comes from US Treasury Daily Interest Rates and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/home-treasury/bill-rates.json`](../../../catalog/models/home-treasury/bill-rates.json) · Store page: https://www.sandbase.ai/model/home-treasury/bill-rates
