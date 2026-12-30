# USAJOBS federal job announcements Salary Summary API: pricing, parameters and code examples

`usajobs/salary-summary` · data API · USAJOBS federal job announcements · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/usajobs-federal-job-announcements.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=usajobs%2Fsalary-summary#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need typical federal salary for an occupation, for example the salary range of 2210 IT jobs posted in 2025, optionally for one agency, department or salary plan.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=usajobs%2Fsalary-summary#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=usajobs%2Fsalary-summary#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "usajobs/salary-summary", "opened_from": "2025-01-01", "position_series": "2210"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('usajobs/salary-summary', {'opened_from': '2025-01-01', 'position_series': '2210'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("usajobs/salary-summary", {
  "opened_from": "2025-01-01",
  "position_series": "2210"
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
	result, err := c.Run(ctx, "usajobs/salary-summary", sandbase.Params{
		"opened_from": "2025-01-01",
		"position_series": "2210",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/usajobs/salary-summary` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `max_pages` | number |  | Upstream pages of 500 postings to read, default 4.  |
| `opened_to` | string |  | Last announcement open date; default today (UTC). Pattern: ^\s*[0-9]{4}-[0-9]{2}-[0-9]{2}\s*$.  |
| `opened_from` | string | yes | First announcement open date (YYYY-MM-DD). Pattern: ^\s*[0-9]{4}-[0-9]{2}-[0-9]{2}\s*$.  |
| `position_series` | string | yes | Four-digit OPM occupational series, e.g. 2210. Pattern: ^\s*[0-9]{4}\s*$.  |
| `hiring_agency_code` | string |  | Optional hiring agency code. Pattern: ^\s*[A-Za-z0-9]{2,8}\s*$.  |
| `hiring_department_code` | string |  | Optional department code. Pattern: ^\s*[A-Za-z0-9]{2,8}\s*$.  |

## Details

This API returns aggregated salary statistics for federal job announcements matching a specific OPM occupational series over an open-date window. It calculates minimum, maximum, mean, median, and quartile figures for posted annual salaries, broken down across the top pay scales and grades. Required inputs are the 4-digit occupational series code and the starting date of the announcement range.

### Use cases

- Calculate the typical starting and maximum salary ranges for GS IT specialists (series 2210) over a specific calendar year.
- Compare federal compensation distributions for an occupation across specific hiring departments or agencies.
- Identify the most common entry grade levels and corresponding median pay for a given occupational series.
- Track shifts in published federal wage ceilings and floors over custom historical date ranges.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/usajobs/salary-summary" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"opened_from": "2025-01-01", "position_series": "2210"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `hiring_agency_code` | string | No | Optional hiring agency code. Pattern: ^\s*[A-Za-z0-9]{2,8}\s*$. |
| `hiring_department_code` | string | No | Optional department code. Pattern: ^\s*[A-Za-z0-9]{2,8}\s*$. |
| `max_pages` | number | No | Upstream pages of 500 postings to read, default 4. |
| `opened_from` | string | Yes | First announcement open date (YYYY-MM-DD). Pattern: ^\s*[0-9]{4}-[0-9]{2}-[0-9]{2}\s*$. |
| `opened_to` | string | No | Last announcement open date; default today (UTC). Pattern: ^\s*[0-9]{4}-[0-9]{2}-[0-9]{2}\s*$. |
| `position_series` | string | Yes | Four-digit OPM occupational series, e.g. 2210. Pattern: ^\s*[0-9]{4}\s*$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "by_pay_scale_grade": [
    {
      "grade_min": "12",
      "pay_scale": "GS",
      "postings": 303,
      "salary_max_median": 120282,
      "salary_min_median": 89924
    }
  ],
  "complete": false,
  "excluded": {
    "no_salary": 0,
    "not_annual": 23,
    "other_pay_scale": 0
  },
  "hiring_agency_code": null,
  "hiring_department_code": null,
  "observed_at_ms": 1798441250796,
  "opened_from": "2025-01-01",
  "opened_to": "2026-12-28",
  "pay_scale": null,
  "position_series": "2210",
  "postings_counted": 1977,
  "postings_fetched": 2000,
  "salary_max": {
    "max": 308300,
    "mean": 145095,
    "median": 142488,
    "min": 1,
    "p25": 115613,
    "p75": 175868
  },
  "salary_min": {
    "max": 210547,
    "mean": 105657,
    "median": 103316,
    "min": 1,
    "p25": 86962,
    "p75": 122857
  },
  "source": "USAJOBS (U.S. Office of Personnel Management), Historic JOA public data API at data.usajobs.gov",
  "total_count": 13142
}
```

### Response fields

| Field | Meaning |
|---|---|
| `position_series` | The four-digit OPM occupational series code analyzed in the response, such as '2210'. |
| `salary_min.median` | The median value of the posted minimum annual salaries across analyzed job announcements, in whole US dollars. |
| `salary_max.median` | The median value of the posted maximum annual salaries across analyzed job announcements, in whole US dollars. |
| `salary_min.p25` | The 25th percentile of posted minimum annual salaries, in whole US dollars. |
| `by_pay_scale_grade[].pay_scale` | The federal pay plan abbreviation for the breakdown group, such as 'GS'. |
| `by_pay_scale_grade[].grade_min` | The minimum starting grade level associated with this pay scale subset, such as '12'. |
| `by_pay_scale_grade[].postings` | The number of eligible job announcements counted within this specific pay scale and grade bracket. |
| `excluded.not_annual` | The number of matching announcements excluded from calculation because their compensation was not listed as an annual rate (e.g., hourly or biweekly). |
| `complete` | A boolean indicating whether all matching records were retrieved, or if the result set was capped by the max_pages limit. |
| `total_count` | The total number of matching job announcements available in the upstream dataset for the given filters. |

### Notes

- Only announcements with explicit annual pay rates are included in calculations; non-annual or missing rates are tallied separately in the 'excluded' object.
- The 'complete' field signals whether the sample represents all postings; increase 'max_pages' (which fetches up to 500 records per page) to sample more than the default 2,000 postings.
- Dates must be passed in 'YYYY-MM-DD' format, and valid series codes can be verified via [usajobs/lookup-occupational-series](lookup-occupational-series.md).
- To find specific announcement listings contributing to these salary bands, use [usajobs/search-announcements](search-announcements.md).
- Data comes from USAJOBS federal job announcements and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/usajobs/salary-summary.json`](../../../catalog/models/usajobs/salary-summary.json) · Store page: https://www.sandbase.ai/model/usajobs/salary-summary
