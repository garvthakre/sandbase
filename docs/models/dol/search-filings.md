# US DOL Labor Certification Employer Filings API: pricing, parameters and code examples

`dol/search-filings` · data API · US DOL Labor Certification · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-dol-labor-certification.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dol%2Fsearch-filings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find what an employer filed and the wages it reported for H-1B, PERM or prevailing wage cases.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dol%2Fsearch-filings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dol%2Fsearch-filings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dol/search-filings", "employer": "google"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dol/search-filings', {'employer': 'google'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dol/search-filings", {
  "employer": "google"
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
	result, err := c.Run(ctx, "dol/search-filings", sandbase.Params{
		"employer": "google",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dol/search-filings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | Worksite city, exact name.  |
| `limit` | number |  | Records per page.  |
| `state` | string |  | Worksite state: two-letter code or name.  |
| `cursor` | string |  | next_cursor from the previous page. Repeat the same other inputs.  |
| `program` | string |  | lca: H-1B, H-1B1 and E-3 labor condition applications. perm: permanent labor certifications. pw: prevailing wage determinations.  |
| `quarter` | number |  | Fiscal quarter of the file. Default: the newest for the fiscal year.  |
| `variant` | string |  | Layout variant where OFLC published two files for one period.  |
| `employer` | string | yes | Employer legal or trade name words, matched as whole words, case-insensitive ("google" matches GOOGLE LLC).  |
| `job_title` | string |  | Words that must appear in the job title or SOC title.  |
| `fiscal_year` | number |  | Federal fiscal year (October to September). Default: the newest published.  |

## Details

This API searches a single U.S. Department of Labor Office of Foreign Labor Certification (OFLC) disclosure file for labor filings matching an employer name. It returns case numbers, filing decisions, visa classifications, job details, and offered versus prevailing wage amounts. Queries can be optionally filtered by worksite location, job title keywords, program type, fiscal year, and fiscal quarter.

### Use cases

- Review the salary and prevailing wage figures an employer offered on recent H-1B or PERM applications.
- Track an employer's certified, denied, or withdrawn labor condition applications within a specific fiscal quarter.
- Identify common job titles, SOC codes, and worksite locations for an employer's foreign worker petitions.
- Audit employer compliance flags, including H-1B dependency and willful violator statuses.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dol/search-filings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"employer": "google"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city` | string | No | Worksite city, exact name. |
| `cursor` | string | No | next_cursor from the previous page. Repeat the same other inputs. |
| `employer` | string | Yes | Employer legal or trade name words, matched as whole words, case-insensitive ("google" matches GOOGLE LLC). |
| `fiscal_year` | number | No | Federal fiscal year (October to September). Default: the newest published. |
| `job_title` | string | No | Words that must appear in the job title or SOC title. |
| `limit` | number | No | Records per page. |
| `program` | string | No | lca: H-1B, H-1B1 and E-3 labor condition applications. perm: permanent labor certifications. pw: prevailing wage determinations. |
| `quarter` | number | No | Fiscal quarter of the file. Default: the newest for the fiscal year. |
| `state` | string | No | Worksite state: two-letter code or name. |
| `variant` | string | No | Layout variant where OFLC published two files for one period. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 50,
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
  "next_cursor": "lZ15bxvJ0cbfjxLwb8KevnsMr4GZsWQdlMRDsmW-CAxG1u4K0cqOJO-RIN89TcmrZVc9zWohwAZmP6yZqaPnV62e4X9G_7i6H71SSgWjQxyPLr5c341e_X8zVmM9NmM39uMwjuN2rNJHaqz0WLVj3Yy1GWs71...",
  "period": "FY2026 Q4",
  "program": "lca",
  "program_name": "H-1B, H-1B1 and E-3 Labor Condition Applications (LCA)",
  "quarter": 4,
  "query": {
    "case_number": null,
    "city": null,
    "employer": "google",
    "fiscal_year": null,
    "job_title": null,
    "limit": 50,
    "program": "lca",
    "quarter": null,
    "soc_code": null,
    "state": null,
    "variant": null
  },
  "records": [
    {
      "begin_date": "2027-02-12",
      "case_number": "I-200-26266-254355",
      "case_status": "Certified",
      "decision_date": "2026-09-30",
      "employer": {
        "city": "Mountain View",
        "naics_code": "541512",
        "name": "Google LLC",
        "postal_code": "94043",
        "state": "CA",
        "trade_name": null
      },
      "end_date": "2030-02-11",
      "fiscal_year": 2026,
      "full_time": "Y",
      "h1b_dependent": "No",
      "job_title": "Senior Software Engineer",
      "offered_wage": {
        "annual_from": 242000,
        "annual_to": null,
        "from": 242000,
        "to": null,
        "unit": "Year"
      },
      "period": "FY2026 Q4",
      "prevailing_wage": {
        "amount": 216017,
        "annual": 216017,
        "level": null,
        "source": "Survey",
        "unit": "Year"
      },
      "program": "lca",
      "quarter": 4,
      "received_date": "2026-09-23",
      "required_education": null,
      "required_experience_months": null,
      "soc_code": "15-1252.00",
      "soc_title": "Software Developers",
      "source_file": "LCA_Disclosure_Data_FY2026_Q4.xlsx",
      "visa_class": "H-1B",
      "willful_violator": "No",
      "worker_positions": 1,
      "worksite": {
        "bls_area": null,
        "city": "Mountain View",
        "county": "SANTA CLARA COUNTY",
        "postal_code": "94043",
        "state": "CA"
      }
    }
  ],
  "scan": {
    "complete": false,
    "compressed_bytes_scanned": 1396659,
    "compressed_bytes_total": 75512258,
    "percent_complete": 1.8,
    "resolved_from_string_table": false,
    "rows_scanned": 2905
  },
  "source": {
    "license": "U.S. Government work; public domain (DOL web policies: https://www.dol.gov/general/aboutdol/copyright). Values are employer-reported as published by OFLC.",
    "name": "U.S. Department of Labor, Employment and Training Administration, Office of Foreign Labor Certification (OFLC) disclosure data",
    "publisher": "U.S. Department of Labor",
    "url": "https://www.dol.gov/agencies/eta/foreign-labor/performance"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].case_number` | Unique case identifier assigned by the Department of Labor, such as an LCA or PERM case number. |
| `records[].case_status` | Final determination status of the filing, such as 'Certified'. |
| `records[].employer.name` | Legal business name of the petitioning employer. |
| `records[].offered_wage.annual_from` | Lower bound of the wage offered to the worker, converted to an annual dollar amount. |
| `records[].prevailing_wage.amount` | Baseline prevailing wage determined for the role and location, expressed in the period specified by prevailing_wage.unit. |
| `records[].visa_class` | Visa program associated with the filing, such as 'H-1B'. |
| `records[].worksite.city` | City where the employment will physically take place. |
| `records[].soc_code` | Standard Occupational Classification (SOC) code assigned to the job position. |
| `scan.complete` | Boolean indicating whether the entire source disclosure file has been processed. |
| `next_cursor` | Opaque pagination token required to resume scanning the remainder of the file in subsequent requests. |

### Notes

- A single request scans only a portion of large disclosure files; repeat calls with the returned 'next_cursor' and identical parameters until 'scan.complete' is true.
- The 'employer' parameter matches full words case-insensitively, meaning searching 'google' matches 'Google LLC'.
- Defaults to the newest quarterly disclosure file for the LCA program unless 'program', 'fiscal_year', or 'quarter' are explicitly specified.
- To discover available quarterly releases and layout variants before querying, consult [dol/disclosure-files](disclosure-files.md).
- Data comes from US DOL Labor Certification and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dol/search-filings.json`](../../../catalog/models/dol/search-filings.json) · Store page: https://www.sandbase.ai/model/dol/search-filings
