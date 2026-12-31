# MyCareersFuture Singapore Job Details API: pricing, parameters and code examples

`mycareersfuture-gov-sg/get-job` · data API · MyCareersFuture Singapore · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mycareersfuture-singapore.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mycareersfuture-gov-sg%2Fget-job#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Fetching the full job description, required skills, minimum years of experience, vacancies, salary, and employer details for a specific posting.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mycareersfuture-gov-sg%2Fget-job#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mycareersfuture-gov-sg%2Fget-job#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mycareersfuture-gov-sg/get-job", "uuid": "0a0194e21232a82c8aaeef34667b26a1"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mycareersfuture-gov-sg/get-job', {'uuid': '0a0194e21232a82c8aaeef34667b26a1'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mycareersfuture-gov-sg/get-job", {
  "uuid": "0a0194e21232a82c8aaeef34667b26a1"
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
	result, err := c.Run(ctx, "mycareersfuture-gov-sg/get-job", sandbase.Params{
		"uuid": "0a0194e21232a82c8aaeef34667b26a1",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mycareersfuture-gov-sg/get-job` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full MyCareersFuture job URL ending in the job UUID.  |
| `uuid` | string |  | MyCareersFuture 32-character job UUID.  |

## Details

The MyCareersFuture Singapore Get Job API retrieves comprehensive information for a single job listing, including full descriptions, salary ranges, required skills, and employer identifiers. Requests require either the 32-character job UUID or the direct job posting URL. Use this endpoint to look up detailed posting data after discovering opportunities through [mycareersfuture-gov-sg/search-jobs](search-jobs.md).

### Use cases

- Display detailed job descriptions and requirements within a custom employment board or career portal.
- Extract structured skill lists and minimum experience thresholds to match candidate resumes against active listings.
- Analyze Singapore compensation trends by monitoring monthly salary ranges across specific industries and seniority levels.
- Retrieve employer identification numbers (UEN) to look up corporate profiles using [mycareersfuture-gov-sg/get-company](get-company.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mycareersfuture-gov-sg/get-job" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"uuid": "0a0194e21232a82c8aaeef34667b26a1"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | No | Full MyCareersFuture job URL ending in the job UUID. |
| `uuid` | string | No | MyCareersFuture 32-character job UUID. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "applications_count": 0,
  "categories": [
    "Sales / Retail"
  ],
  "company_name": "NIPPON SANSO SINGAPORE LTD.",
  "company_uen": "196400172G",
  "description": "About us\nNIPPON SANSO SINGAPORE LTD is a leading industrial gases and solutions provider, delivering innovative products and services to diverse industries a...",
  "district": "D22 Jurong, Jurong Island, Tuas",
  "employment_types": [
    "Permanent"
  ],
  "expiry_date": "2027-01-27",
  "job_post_id": "MCF-2026-2283967",
  "minimum_years_experience": 2,
  "number_of_vacancies": 1,
  "position_levels": [
    "Executive"
  ],
  "postal_code": "628128",
  "posted_date": "2026-12-28",
  "region": "West",
  "salary_max": 5500,
  "salary_min": 3500,
  "salary_type": "Monthly",
  "skills": [
    "Microsoft CRM"
  ],
  "source_url": "https://api.mycareersfuture.gov.sg/v2/jobs/0a0194e21232a82c8aaeef34667b26a1",
  "status": "Open",
  "title": "Industrial Gas Sales Executive",
  "url": "https://www.mycareersfuture.gov.sg/job/0a0194e21232a82c8aaeef34667b26a1",
  "uuid": "0a0194e21232a82c8aaeef34667b26a1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `uuid` | The unique 32-character hexadecimal identifier for the job posting. |
| `company_uen` | The Unique Entity Number (UEN) of the hiring company registered in Singapore. |
| `description` | The full plain-text job description, duties, and organizational background. |
| `salary_min` | The minimum base salary offered for the role as an integer. |
| `salary_max` | The maximum base salary offered for the role as an integer. |
| `salary_type` | The payment frequency for the listed compensation range, such as 'Monthly'. |
| `minimum_years_experience` | The minimum required professional work experience in years as an integer. |
| `skills[]` | An array of specific technical and domain skills requested by the employer. |
| `posted_date` | The initial publication date of the listing in ISO 8601 YYYY-MM-DD format. |
| `expiry_date` | The closing date when the job listing stops accepting applications in ISO 8601 YYYY-MM-DD format. |

### Notes

- You can provide either the 32-character `uuid` or the full canonical `url` ending in the UUID.
- Dates for `posted_date` and `expiry_date` are formatted as YYYY-MM-DD calendar strings.
- Retrieve employer information such as `company_uen` to query related entity details via [mycareersfuture-gov-sg/get-company](get-company.md).
- Data comes from MyCareersFuture Singapore and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mycareersfuture-gov-sg/get-job.json`](../../../catalog/models/mycareersfuture-gov-sg/get-job.json) · Store page: https://www.sandbase.ai/model/mycareersfuture-gov-sg/get-job
