# Japan MOF sanctions list and JGB yields Jgb Yields API: pricing, parameters and code examples

`mof-go-jp/jgb-yields` · data API · Japan MOF sanctions list and JGB yields · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/japan-mof-sanctions-list-and-jgb-yields.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mof-go-jp%2Fjgb-yields#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For the JGB yield curve on a date or a daily yield series over a date range.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mof-go-jp%2Fjgb-yields#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mof-go-jp%2Fjgb-yields#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mof-go-jp/jgb-yields"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mof-go-jp/jgb-yields', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mof-go-jp/jgb-yields", {});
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
	result, err := c.Run(ctx, "mof-go-jp/jgb-yields", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mof-go-jp/jgb-yields` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | next_cursor of the previous page. Carries the range, tenors and page size; the other inputs are ignored when it is given.  |
| `tenors` | array |  | Tenors to return, e.g. ["2y", "10y", "30y"]. Omit for all 15.  |
| `end_date` | string |  | Latest date to include (inclusive), YYYY-MM-DD. Omit for the latest published day. A range with no business days (a weekend or holiday) returns no rows. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `page_size` | number |  | Rows per page; next_cursor continues to older rows.  |
| `start_date` | string |  | Earliest date to include (inclusive), YYYY-MM-DD. Omit for no lower bound (data starts 1974-09-24). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API returns daily Japanese Government Bond (JGB) benchmark yields by tenor as published by Japan's Ministry of Finance, dating back to September 1974. Results are ordered newest first and report yields in percent. All request parameters are optional, allowing users to filter by date ranges, specific tenors, or paginate through historical records.

### Use cases

- Fetch the most recent JGB yield curve across all standard benchmark tenors.
- Track historical 10-year and 30-year JGB yield movements over a specific multi-year date range.
- Retrieve daily sovereign bond rate inputs for financial asset pricing and risk models.
- Monitor short-end versus long-end yield spreads by requesting specific tenors like 2y and 10y.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mof-go-jp/jgb-yields" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor of the previous page. Carries the range, tenors and page size; the other inputs are ignored when it is given. |
| `end_date` | string | No | Latest date to include (inclusive), YYYY-MM-DD. Omit for the latest published day. A range with no business days (a weekend or holiday) returns no rows. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `page_size` | number | No | Rows per page; next_cursor continues to older rows. |
| `start_date` | string | No | Earliest date to include (inclusive), YYYY-MM-DD. Omit for no lower bound (data starts 1974-09-24). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `tenors` | array<string> | No | Tenors to return, e.g. ["2y", "10y", "30y"]. Omit for all 15. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "end_date": null,
  "next_cursor": "eyJ2IjoxLCJzIjpudWxsLCJlIjpudWxsLCJiIjoiMjAyNS0xMi0xNiIsInQiOltdLCJuIjoyNTB9",
  "observed_at_ms": 1798473763479,
  "retrieved_at": "2026-12-28T16:02:43Z",
  "rows": [
    {
      "date": "2026-12-25",
      "yields": {
        "10y": 2.765,
        "15y": 3.347,
        "1y": 1.779,
        "20y": 3.695,
        "25y": 4.002,
        "2y": 1.892,
        "30y": 4.032,
        "3y": 1.947,
        "40y": 4.079,
        "4y": 2.072,
        "5y": 2.164,
        "6y": 2.24,
        "7y": 2.349,
        "8y": 2.483,
        "9y": 2.622
      }
    }
  ],
  "source_urls": [
    "https://www.mof.go.jp/english/policy/jgbs/reference/interest_rate/jgbcme.csv"
  ],
  "start_date": null,
  "tenors": [
    "1y"
  ],
  "total": 13368,
  "unit": "percent"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `rows[].date` | The publication date for the observed bond yields in YYYY-MM-DD format. |
| `rows[].yields` | A mapping of bond tenor keys (such as 1y, 10y, or 40y) to their benchmark yields expressed as percentage numbers. |
| `unit` | The measurement unit for the yield values, which is percent. |
| `total` | The total number of historical daily yield records available matching the criteria. |
| `next_cursor` | An opaque string token used to fetch the next page of older historical records. |
| `retrieved_at` | An ISO 8601 UTC timestamp indicating when the dataset was retrieved. |
| `source_urls[]` | The direct Ministry of Finance CSV source URLs used to generate the response. |
| `tenors[]` | The list of tenor identifiers included in the yield records. |

### Notes

- Dates for start_date and end_date must be formatted as YYYY-MM-DD; omitting both returns the most recent data starting from the latest business day.
- If the selected date range falls entirely on weekends or Japanese public holidays, the rows array will return empty.
- Pagination is handled via next_cursor, which preserves previous query settings such as date boundaries and tenor selections while ignoring other query arguments when passed.
- You can verify upstream data availability and fetch times using [mof-go-jp/source-status](source-status.md).
- Data comes from Japan MOF sanctions list and JGB yields and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mof-go-jp/jgb-yields.json`](../../../catalog/models/mof-go-jp/jgb-yields.json) · Store page: https://www.sandbase.ai/model/mof-go-jp/jgb-yields
