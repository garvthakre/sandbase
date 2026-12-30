# US DOL Labor Certification Wage Stats API: pricing, parameters and code examples

`dol/wage-stats` · data API · US DOL Labor Certification · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-dol-labor-certification.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dol%2Fwage-stats#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Benchmark what employers report paying for a role in an area, from H-1B LCA, PERM or prevailing wage records.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dol%2Fwage-stats#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dol%2Fwage-stats#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dol/wage-stats", "job_title": "software engineer"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dol/wage-stats', {'job_title': 'software engineer'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dol/wage-stats", {
  "job_title": "software engineer"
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
	result, err := c.Run(ctx, "dol/wage-stats", sandbase.Params{
		"job_title": "software engineer",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dol/wage-stats` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | Worksite city.  |
| `state` | string |  | Worksite state code or name.  |
| `cursor` | string |  | next_cursor from the previous page. Repeat the same other inputs.  |
| `program` | string |  | lca: H-1B, H-1B1 and E-3 labor condition applications. perm: permanent labor certifications. pw: prevailing wage determinations.  |
| `quarter` | number |  | Fiscal quarter of the file. Default: the newest for the fiscal year.  |
| `variant` | string |  | Layout variant where OFLC published two files for one period.  |
| `employer` | string |  | Only this employer (whole-word match).  |
| `soc_code` | string |  | SOC code or prefix, e.g. 15-1252.  |
| `job_title` | string |  | Words that must appear in the job title or SOC title.  |
| `fiscal_year` | number |  | Federal fiscal year (October to September). Default: the newest published.  |

## Details

This API calculates wage distribution statistics from US Department of Labor foreign labor certification disclosure files, excluding withdrawn and denied records. Requests filter on a target job title or SOC code, with optional constraints for worksite city, state, employer, fiscal year, and filing program. The response returns counts, annualized percentiles for offered and prevailing wages, wage level distributions, and scan progression status.

### Use cases

- Benchmark compensation bands for specific occupations across different worksite cities and states.
- Compare employer-offered salaries against certified prevailing wage levels for H-1B or PERM filings.
- Analyze the distribution of experience tiers (Wage Levels I through IV) for roles at a specific company.
- Track historical median wage trends across fiscal quarters for targeted SOC codes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dol/wage-stats" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"job_title": "software engineer"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city` | string | No | Worksite city. |
| `cursor` | string | No | next_cursor from the previous page. Repeat the same other inputs. |
| `employer` | string | No | Only this employer (whole-word match). |
| `fiscal_year` | number | No | Federal fiscal year (October to September). Default: the newest published. |
| `job_title` | string | No | Words that must appear in the job title or SOC title. |
| `program` | string | No | lca: H-1B, H-1B1 and E-3 labor condition applications. perm: permanent labor certifications. pw: prevailing wage determinations. |
| `quarter` | number | No | Fiscal quarter of the file. Default: the newest for the fiscal year. |
| `soc_code` | string | No | SOC code or prefix, e.g. 15-1252. |
| `state` | string | No | Worksite state code or name. |
| `variant` | string | No | Layout variant where OFLC published two files for one period. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "file": {
    "fiscal_year": 2026,
    "name": "LCA_Disclosure_Data_FY2026_Q4.xlsx",
    "period": "FY2026 Q4",
    "program": "lca",
    "quarter": 4,
    "size_bytes": 80152538,
    "url": "https://www.dol.gov/media/LCA_Disclosure_Data_FY2026_Q4.xlsx",
    "variant": null
  },
  "fiscal_year": 2026,
  "next_cursor": "lV3rctw2k91HSen3lE3cAVe-VJG0ZF1Gt5Esy9racimynKgiX9aSnWRTefdFg6AloBsCxj88FHHYALrRwDkEOfPPxq839xsvhFCdNUbKxcbV59u7jRf_3S3Ygi_EQi30wizswi2YP8UWjC-YW_BuwcWCywVXC...",
  "period": "FY2026 Q4",
  "program": "lca",
  "program_name": "H-1B, H-1B1 and E-3 Labor Condition Applications (LCA)",
  "quarter": 4,
  "query": {
    "case_number": null,
    "city": null,
    "employer": null,
    "fiscal_year": null,
    "job_title": "software engineer",
    "limit": 1,
    "program": "lca",
    "quarter": null,
    "soc_code": null,
    "state": null,
    "variant": null
  },
  "scan": {
    "complete": false,
    "compressed_bytes_scanned": 41885968,
    "compressed_bytes_total": 75512258,
    "percent_complete": 55.5,
    "resolved_from_string_table": false,
    "rows_scanned": 84412
  },
  "source": {
    "license": "U.S. Government work; public domain (DOL web policies: https://www.dol.gov/general/aboutdol/copyright). Values are employer-reported as published by OFLC.",
    "name": "U.S. Department of Labor, Employment and Training Administration, Office of Foreign Labor Certification (OFLC) disclosure data",
    "publisher": "U.S. Department of Labor",
    "url": "https://www.dol.gov/agencies/eta/foreign-labor/performance"
  },
  "stats": {
    "cases_matched": 8068,
    "complete": false,
    "method": "Cases whose job title or SOC title contains the job_title words (or whose SOC code starts with soc_code) at a worksite in the given state and city; withdrawn...",
    "offered_wage_annual": {
      "count": 8066,
      "max": 1700000,
      "mean": 164226.69,
      "median": 155500,
      "min": 60000,
      "p10": 108500,
      "p25": 125500,
      "p75": 199500,
      "p90": 236500
    },
    "offered_wage_basis": "Wage rate of pay offered on the LCA (from), annualized",
    "prevailing_wage_annual": {
      "count": 8068,
      "max": 306503,
      "mean": 148502.28,
      "median": 138500,
      "min": 48984,
      "p10": 100500,
      "p25": 116500,
      "p75": 178500,
      "p90": 216500
    },
    "prevailing_wage_basis": "Prevailing wage on the LCA, annualized",
    "wage_level_counts": {
      "I": 807,
      "II": 2603,
      "III": 1172,
      "IV": 1963,
      "unspecified": 1523
    }
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `file.name` | Filename of the Department of Labor OFLC disclosure file analyzed for the query. |
| `scan.percent_complete` | Percentage of the underlying disclosure file scanned so far, formatted as a float from 0 to 100. |
| `stats.complete` | Boolean indicating whether the entire disclosure file has been evaluated; if false, additional calls are needed. |
| `stats.cases_matched` | Total number of qualifying application records that matched the query criteria in the scanned portion of the file. |
| `stats.offered_wage_annual.median` | Median annualized offered wage in US dollars across matched filings. |
| `stats.offered_wage_annual.p75` | 75th percentile annualized offered wage in US dollars across matched filings. |
| `stats.prevailing_wage_annual.mean` | Mean annualized prevailing wage determination in US dollars for matched filings. |
| `stats.wage_level_counts.I` | Count of matched filings categorized under prevailing wage Level I (entry level). |
| `next_cursor` | Opaque pagination token to pass in the cursor parameter of the next call when stats.complete is false. |

### Notes

- Because disclosure files can be tens of megabytes, queries scan incrementally; send repeat requests with the received next_cursor value until stats.complete is true.
- The program parameter selects the filing type: lca for H-1B, H-1B1, and E-3 filings, perm for permanent certifications, or pw for prevailing wage determinations.
- To retrieve individual underlying records rather than aggregate salary statistics, use [dol/search-filings](search-filings.md).
- Data comes from US DOL Labor Certification and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dol/wage-stats.json`](../../../catalog/models/dol/wage-stats.json) · Store page: https://www.sandbase.ai/model/dol/wage-stats
