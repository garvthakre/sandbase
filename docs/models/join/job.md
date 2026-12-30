# JOIN job ads Job API: pricing, parameters and code examples

`join/job` · data API · JOIN job ads · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/join-job-ads.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=join%2Fjob#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When you have a job id or last_id from jobs, or a pasted ad URL (join.com/companies/<slug>/<id_param> or join.com/jobs/<last_id>), and need the description, salary, hours, vacation or contract terms.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=join%2Fjob#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=join%2Fjob#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "join/job", "job_id": "41457"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('join/job', {'job_id': '41457'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("join/job", {
  "job_id": "41457"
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
	result, err := c.Run(ctx, "join/job", sandbase.Params{
		"job_id": "41457",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/join/job` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted ad URL https://join.com/companies/<slug>/<id_param> or https://join.com/jobs/<last_id>. Exactly one of job_id or url. Pattern: ^https?://.  |
| `job_id` | string |  | JOIN job id (items[].id) or last_id (the numeric prefix of id_param); both resolve to the same ad. A last_id superseded when the employer refreshed the ad still resolves; the output carries the current last_id,…  |

## Details

This API retrieves full details for a single job listing on JOIN by merging data from the public ad page and candidate GraphQL endpoints. It accepts either an internal job ID, a numeric ad refresh ID, or a direct JOIN job URL. The response includes the Markdown-formatted job description, company metadata, office location, employment terms, and salary details.

### Use cases

- Extract the complete job description in Markdown format for a specific posting.
- Retrieve contract specifications such as working hours, vacation days, and contract type.
- Verify work model parameters including hybrid arrangement policies and weekly required in-office days.
- Map job listings to structured geographic attributes such as city UUID, country ISO code, and street address.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/join/job" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"job_id": "41457"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `job_id` | string | No | JOIN job id (items[].id) or last_id (the numeric prefix of id_param); both resolve to the same ad. A last_id superseded when the employer refreshed the ad still resolves; the output carries the current last_id, id_param and url. Pattern: ^[0-9]{1,12}$. |
| `url` | string | No | A pasted ad URL https://join.com/companies/<slug>/<id_param> or https://join.com/jobs/<last_id>. Exactly one of job_id or url. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "benefits": null,
  "category": {
    "id": 344,
    "name": "SAP/ERP-Beratung, Entwicklung"
  },
  "city": {
    "country": "Deutschland",
    "id": "e732301e-cde9-426d-ac6d-a0cde7454c42",
    "name": "München",
    "region": null
  },
  "company": {
    "id": 1067,
    "location": null,
    "name": "Accenture",
    "slug": "accenture",
    "url": "https://join.com/companies/accenture",
    "website": "https://www.accenture.com/de-en/careers"
  },
  "contract_type": {
    "id": 24,
    "name": "Unbefristeter Arbeitsvertrag"
  },
  "country": {
    "id": 86,
    "iso3166": "DE",
    "name": "Deutschland"
  },
  "created_at": "2018-10-29T11:52:44.363Z",
  "description": "Gestalte die digitale Zukunft systemrelevanter Industrien – mit SAP S/4HANA und deinem Innovationsgeist!\n\n**Deine Mission**\n\nMehr als Beratung – eine Transfo...",
  "documents": [],
  "employment_terms": {
    "annual_vacation_days": null,
    "duration_months": null,
    "probation_months": null,
    "start_date": null,
    "weekly_working_hours": null
  },
  "employment_type": {
    "google_type": "FULL_TIME",
    "id": 6,
    "name": "Angestellte/r"
  },
  "hybrid": {
    "type": "FLEXIBLE",
    "weekly_in_office_days": 3
  },
  "id": 41457,
  "id_param": "17056978-sap-business-transformation-resources-all-genders",
  "intro": null,
  "language": {
    "iso6391": "de",
    "locale": "de-de",
    "name": null
  },
  "last_id": 17056978,
  "observed_at_ms": 1798442046555,
  "office": {
    "city_name": "München",
    "country_name": "Deutschland",
    "postal_code": "81541",
    "street_name": "Balanstraße",
    "street_number": "73"
  },
  "og_image_url": "https://cdn.join.com/ogimages/41457/1797417289004.png",
  "outro": null,
  "remote_region": null,
  "remote_type": null,
  "requirements": null,
  "salary": {
    "frequency": null,
    "from": null,
    "shown": null,
    "to": null
  },
  "settings": {
    "apply_later": null,
    "job_sharing": null,
    "show_salary": null
  },
  "source": "join.com",
  "source_url": "https://join.com/jobs/41457",
  "status": "ONLINE",
  "tasks": null,
  "title": "SAP Business Transformation Resources (all genders)",
  "updated_at": "2026-12-20T13:30:24.744Z",
  "url": "https://join.com/companies/accenture/17056978-sap-business-transformation-resources-all-genders",
  "workplace_type": "HYBRID"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The persistent numeric identifier for the job ad. |
| `last_id` | The numeric ID corresponding to the latest refreshed version of the job ad. |
| `description` | The primary job post body text converted into Markdown format. |
| `company.name` | The display name of the employer listing the job. |
| `employment_type.google_type` | Standard employment type mapping corresponding to Google Jobs schema, such as FULL_TIME. |
| `hybrid.weekly_in_office_days` | The expected number of days required in the office per week under a hybrid work arrangement. |
| `office.postal_code` | The postal code for the company's designated local office address. |
| `country.iso3166` | The two-letter ISO 3166-1 alpha-2 country code where the position is located. |
| `salary.frequency` | The payout frequency interval for listed salary ranges, such as monthly or yearly, or null if undisclosed. |
| `status` | The current publication status of the posting, such as ONLINE. |

### Notes

- Provide exactly one lookup parameter: either a numeric `job_id` (or `last_id`) or a complete JOIN listing `url`.
- Superseded `last_id` values from refreshed postings still resolve to the current active listing and will return the updated `last_id` and canonical `url`.
- Recruiter contact names and direct email addresses are excluded from the output.
- You can discover valid job identifiers to query with this endpoint using [join/jobs](jobs.md).
- Data comes from JOIN job ads and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/join/job.json`](../../../catalog/models/join/job.json) · Store page: https://www.sandbase.ai/model/join/job
