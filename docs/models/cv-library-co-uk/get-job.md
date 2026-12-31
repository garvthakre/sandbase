# CV-Library UK Job Details API: pricing, parameters and code examples

`cv-library-co-uk/get-job` · data API · CV-Library UK · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cv-library-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cv-library-co-uk%2Fget-job#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Reading the full description, employer, location, and salary of a specific CV-Library job posting.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cv-library-co-uk%2Fget-job#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cv-library-co-uk%2Fget-job#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cv-library-co-uk/get-job", "job_id": "225964260"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cv-library-co-uk/get-job', {'job_id': '225964260'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cv-library-co-uk/get-job", {
  "job_id": "225964260"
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
	result, err := c.Run(ctx, "cv-library-co-uk/get-job", sandbase.Params{
		"job_id": "225964260",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cv-library-co-uk/get-job` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full cv-library.co.uk job URL.  |
| `job_id` | string |  | Numeric CV-Library job ID.  |

## Details

The CV-Library UK Get Job API retrieves comprehensive information for an individual job posting on cv-library.co.uk. It accepts either a numeric job ID or the full CV-Library job posting URL as input. The returned data includes the full job description, hiring company, employment type, location details, and active dates.

### Use cases

- Retrieve the full description and requirements for a specific CV-Library listing.
- Verify the employer name and posting dates for an active role.
- Extract location details such as postal code, locality, and region for UK job mapping.
- Check expiration dates to identify when a listing is no longer valid.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cv-library-co-uk/get-job" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"job_id": "225964260"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `job_id` | string | No | Numeric CV-Library job ID. |
| `url` | string | No | Full cv-library.co.uk job URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": null,
  "date_posted": "2026-12-28T01:04:08Z",
  "description": "White Collar Factory (95009), United Kingdom, London, LondonStaff Software Engineer Job Title: Staff Software Development Engineer - Services Location: Londo...",
  "employer": "Capital One",
  "employment_type": [
    "FULL_TIME"
  ],
  "id": "225964260",
  "locality": "Bunhill, Greater London",
  "postal_code": "EC1Y 8AF",
  "region": "England",
  "salary_currency": null,
  "salary_max": null,
  "salary_min": null,
  "salary_unit": null,
  "title": "Staff Software Engineer",
  "url": "https://www.cv-library.co.uk/job/225964260/staff-software-engineer",
  "valid_through": "2027-01-27T01:04:08.000Z"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The numeric identifier for the CV-Library job listing as a string. |
| `title` | The official job title displayed on the posting. |
| `employer` | The name of the hiring organization or recruitment agency. |
| `description` | The complete text of the job description and role details. |
| `employment_type[]` | An array of employment type terms, such as FULL_TIME. |
| `locality` | The specific neighborhood, borough, or city area for the role. |
| `postal_code` | The UK postal code associated with the workplace location. |
| `date_posted` | The date and time the job was published, formatted as an ISO 8601 UTC timestamp. |
| `valid_through` | The expiration timestamp for the job posting, formatted as an ISO 8601 UTC string. |
| `url` | The canonical URL to the live job listing on cv-library.co.uk. |

### Notes

- Requests accept either a numeric `job_id` or a complete `url` pointing to a cv-library.co.uk job page.
- Salary fields (`salary_min`, `salary_max`, `salary_currency`, and `salary_unit`) return `null` when compensation is undisclosed.
- To find relevant listings by sector before querying individual roles, use [cv-library-co-uk/browse-category](browse-category.md).
- Data comes from CV-Library UK and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cv-library-co-uk/get-job.json`](../../../catalog/models/cv-library-co-uk/get-job.json) · Store page: https://www.sandbase.ai/model/cv-library-co-uk/get-job
