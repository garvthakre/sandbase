# US DOL Labor Certification Case API: pricing, parameters and code examples

`dol/case` · data API · US DOL Labor Certification · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-dol-labor-certification.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dol%2Fcase#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have an OFLC case number and need its status, employer, job, worksite and wages.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dol%2Fcase#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dol%2Fcase#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dol/case", "case_number": "I-200-25266-329729"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dol/case', {'case_number': 'I-200-25266-329729'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dol/case", {
  "case_number": "I-200-25266-329729"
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
	result, err := c.Run(ctx, "dol/case", sandbase.Params{
		"case_number": "I-200-25266-329729",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dol/case` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | next_cursor from the previous page. Repeat the same other inputs.  |
| `program` | string |  | lca: H-1B, H-1B1 and E-3 labor condition applications. perm: permanent labor certifications. pw: prevailing wage determinations.  |
| `quarter` | number |  | Fiscal quarter of the file. Default: the newest for the fiscal year.  |
| `variant` | string |  | Layout variant where OFLC published two files for one period.  |
| `case_number` | string | yes | OFLC case number, e.g. I-200-25267-123456.  |
| `fiscal_year` | number |  | Federal fiscal year (October to September). Default: the newest published.  |

## Details

This API retrieves a single Office of Foreign Labor Certification (OFLC) record by its case number from a specific disclosure file. It requires an OFLC case number and can optionally target a specific program, federal fiscal year, quarter, or file layout variant. If the record is not located in the initial scan batch, the endpoint returns a cursor to resume the search in subsequent calls.

### Use cases

- Verify the certification status and decision date for an H-1B, PERM, or prevailing wage case number.
- Look up employer details and worksite addresses associated with a specific foreign labor filing.
- Extract offered wages and prevailing wage levels approved for an individual foreign worker petition.
- Confirm the Standard Occupational Classification (SOC) code and job title filed under a known case ID.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dol/case" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"case_number": "I-200-25266-329729", "fiscal_year": 2025, "quarter": 4}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `case_number` | string | Yes | OFLC case number, e.g. I-200-25267-123456. |
| `cursor` | string | No | next_cursor from the previous page. Repeat the same other inputs. |
| `fiscal_year` | number | No | Federal fiscal year (October to September). Default: the newest published. |
| `program` | string | No | lca: H-1B, H-1B1 and E-3 labor condition applications. perm: permanent labor certifications. pw: prevailing wage determinations. |
| `quarter` | number | No | Fiscal quarter of the file. Default: the newest for the fiscal year. |
| `variant` | string | No | Layout variant where OFLC published two files for one period. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "file": {
    "fiscal_year": 2025,
    "name": "LCA_Disclosure_Data_FY2025_Q4.xlsx",
    "period": "FY2025 Q4",
    "program": "lca",
    "quarter": 4,
    "size_bytes": 79134156,
    "url": "https://www.dol.gov/sites/dolgov/files/ETA/oflc/pdfs/LCA_Disclosure_Data_FY2025_Q4.xlsx",
    "variant": null
  },
  "fiscal_year": 2025,
  "found": true,
  "next_cursor": null,
  "period": "FY2025 Q4",
  "program": "lca",
  "program_name": "H-1B, H-1B1 and E-3 Labor Condition Applications (LCA)",
  "quarter": 4,
  "query": {
    "case_number": "I-200-25266-329729",
    "city": null,
    "employer": null,
    "fiscal_year": 2025,
    "job_title": null,
    "limit": 1,
    "program": "lca",
    "quarter": 4,
    "soc_code": null,
    "state": null,
    "variant": null
  },
  "record": {
    "begin_date": "2025-11-01",
    "case_number": "I-200-25266-329729",
    "case_status": "Certified",
    "decision_date": "2025-09-30",
    "employer": {
      "city": "Mountain View",
      "naics_code": "541512",
      "name": "Google LLC",
      "postal_code": "94043",
      "state": "CA",
      "trade_name": null
    },
    "end_date": "2028-10-31",
    "fiscal_year": 2025,
    "full_time": "Y",
    "h1b_dependent": "No",
    "job_title": "Software Engineer",
    "offered_wage": {
      "annual_from": 230000,
      "annual_to": null,
      "from": 230000,
      "to": null,
      "unit": "Year"
    },
    "period": "FY2025 Q4",
    "prevailing_wage": {
      "amount": 226138,
      "annual": 226138,
      "level": "III",
      "source": null,
      "unit": "Year"
    },
    "program": "lca",
    "quarter": 4,
    "received_date": "2025-09-23",
    "required_education": null,
    "required_experience_months": null,
    "soc_code": "15-1252.00",
    "soc_title": "Software Developers",
    "source_file": "LCA_Disclosure_Data_FY2025_Q4.xlsx",
    "visa_class": "H-1B",
    "willful_violator": "No",
    "worker_positions": 1,
    "worksite": {
      "bls_area": null,
      "city": "Sunnyvale",
      "county": null,
      "postal_code": "94089",
      "state": "CA"
    }
  },
  "scan": {
    "complete": true,
    "compressed_bytes_scanned": 508962,
    "compressed_bytes_total": 74525043,
    "percent_complete": 0.7,
    "resolved_from_string_table": false,
    "rows_scanned": 1114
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
| `found` | Boolean flag indicating whether the requested case was found in the inspected disclosure file. |
| `next_cursor` | Pagination cursor string to pass in the subsequent request if the search file scan is incomplete, or null when complete. |
| `record.case_status` | Current adjudication status of the filing, such as 'Certified'. |
| `record.employer.name` | Legal business name of the petitioning employer. |
| `record.offered_wage.from` | Starting base wage offered to the worker, expressed in units defined by offered_wage.unit. |
| `record.offered_wage.unit` | Pay frequency for the offered wage, such as 'Year' or 'Hour'. |
| `record.prevailing_wage.amount` | Regulatory prevailing wage threshold determined for the position and location. |
| `record.worksite.city` | City where the employment will physically take place. |
| `scan.complete` | Boolean indicating whether the disclosure file scan finished evaluating rows. |

### Notes

- Case number prefixes indicate the default program: 'I-200' for LCA (H-1B, H-1B1, E-3), 'G-100' for PERM, and 'P-100' for prevailing wage determinations.
- If 'scan.complete' is false and 'next_cursor' is provided, pass the cursor string alongside the original parameters to continue scanning the dataset.
- If you need to query across multiple filings using criteria like employer name or job title instead of a single case number, use [dol/search-filings](search-filings.md).
- Data comes from US DOL Labor Certification and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dol/case.json`](../../../catalog/models/dol/case.json) · Store page: https://www.sandbase.ai/model/dol/case
