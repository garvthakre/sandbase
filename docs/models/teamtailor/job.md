# Teamtailor career sites Job API: pricing, parameters and code examples

`teamtailor/job` · data API · Teamtailor career sites · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/teamtailor-career-sites.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=teamtailor%2Fjob#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When you have a job id from jobs or a pasted job URL and need the full description, the employment type, remote eligibility or the applicant location requirements.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=teamtailor%2Fjob#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=teamtailor%2Fjob#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "teamtailor/job", "url": "https://cameramatics-1639649453.teamtailor.com/jobs/8426617-senior-cloud-data-engineer-remote"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('teamtailor/job', {'url': 'https://cameramatics-1639649453.teamtailor.com/jobs/8426617-senior-cloud-data-engineer-remote'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("teamtailor/job", {
  "url": "https://cameramatics-1639649453.teamtailor.com/jobs/8426617-senior-cloud-data-engineer-remote"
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
	result, err := c.Run(ctx, "teamtailor/job", sandbase.Params{
		"url": "https://cameramatics-1639649453.teamtailor.com/jobs/8426617-senior-cloud-data-engineer-remote",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/teamtailor/job` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted job URL https://<tenant>.teamtailor.com/jobs/<job_id>[-<slug>][/applications/new]. Exactly one of url or tenant+job_id. Pattern: ^https?://.  |
| `job_id` | string |  | Numeric job id (identifier.value / the leading number of the job URL slug, e.g. 8426617). The full <id>-<slug> form is accepted too. Pattern: ^[0-9]{1,20}(-[A-Za-z0-9-]*)?$.  |
| `tenant` | string |  | The employer's Teamtailor tenant: the subdomain of https://<tenant>.teamtailor.com (e.g. cameramatics-1639649453, career, oatly). Case-insensitive. Career sites served on an employer's own domain are not accepted; use…  |

## Details

This API retrieves detailed information for a single job opening published on a Teamtailor career site. It extracts schema.org JobPosting structured data, page attributes, full descriptions, remote work statuses, and application links. Requests require either a direct job URL or a combination of the tenant subdomain and job ID.

### Use cases

- Extract full HTML and plain-text job descriptions for a specific opening.
- Check candidate location restrictions and telecommute eligibility for remote roles.
- Retrieve direct application form URLs to direct candidates to the employer's application page.
- Import structured hiring organization details, employment types, and physical office locations into an internal job board.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/teamtailor/job" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://cameramatics-1639649453.teamtailor.com/jobs/8426617-senior-cloud-data-engineer-remote"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `job_id` | string | No | Numeric job id (identifier.value / the leading number of the job URL slug, e.g. 8426617). The full <id>-<slug> form is accepted too. Pattern: ^[0-9]{1,20}(-[A-Za-z0-9-]*)?$. |
| `tenant` | string | No | The employer's Teamtailor tenant: the subdomain of https://<tenant>.teamtailor.com (e.g. cameramatics-1639649453, career, oatly). Case-insensitive. Career sites served on an employer's own domain are not accepted; use the tenant subdomain. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]{0,62}$. |
| `url` | string | No | A pasted job URL https://<tenant>.teamtailor.com/jobs/<job_id>[-<slug>][/applications/new]. Exactly one of url or tenant+job_id. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "applicant_location_requirements": [
    "Ireland"
  ],
  "apply_url": "https://cameramatics-1639649453.teamtailor.com/jobs/8426617-senior-cloud-data-engineer-remote/applications/new",
  "attributes": [
    {
      "label": "Department",
      "value": "Development"
    }
  ],
  "date_posted": "2026-09-21T11:21:10+01:00",
  "department": "Development",
  "description_html": "<p><strong>Who we are</strong></p><p><span>We’re on a mission to transform how fleets operate, using cutting-edge camera technology, AI, machine learning and...",
  "description_text": "Who we are\nWe’re on a mission to transform how fleets operate, using cutting-edge camera technology, AI, machine learning and telematics to make roads safer ...",
  "employment_type": "FULL_TIME",
  "hiring_organization": {
    "logo": "https://images.teamtailor-cdn.com/images/s3/teamtailor-production/logotype-v3/image_uploads/7602f9e9-6b3b-41d1-a520-a8c099121de3/original.png",
    "name": "CameraMatics",
    "url": "https://cameramatics-1639649453.teamtailor.com"
  },
  "id": 8426617,
  "job_location_type": "TELECOMMUTE",
  "locations": [
    {
      "city": "Porto",
      "country_code": "PT",
      "postal_code": "2205",
      "region": null,
      "street_address": "Portugal"
    }
  ],
  "observed_at_ms": 1798442070679,
  "remote_status": "Fully Remote",
  "role": "Cloud Data Engineer",
  "salary": null,
  "source": "teamtailor.com",
  "source_url": "https://cameramatics-1639649453.teamtailor.com/jobs/8426617-senior-cloud-data-engineer-remote",
  "tenant": "cameramatics-1639649453",
  "tenant_url": "https://cameramatics-1639649453.teamtailor.com",
  "title": "Senior Cloud Data Engineer (Remote)",
  "url": "https://cameramatics-1639649453.teamtailor.com/jobs/8426617-senior-cloud-data-engineer-remote",
  "valid_through": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique numeric identifier for the job opening. |
| `title` | The job opening title as published on the career page. |
| `description_text` | The full text of the job description with formatting tags stripped. |
| `employment_type` | The schema.org employment type classification, such as FULL_TIME. |
| `job_location_type` | The remote classification flag from schema.org metadata, such as TELECOMMUTE. |
| `applicant_location_requirements[]` | A list of geographic areas where candidates must be located to apply. |
| `locations[].country_code` | Two-letter ISO country code associated with an office or physical job location. |
| `apply_url` | Direct URL pointing to the candidate submission page for this opening. |
| `hiring_organization.name` | The name of the company offering the position. |

### Notes

- Requests must provide either `url` or both `tenant` and `job_id`; custom domain career URLs are not supported and require the underlying tenant subdomain.
- The `job_id` parameter accepts either the raw numeric identifier or the complete `<id>-<slug>` string from the URL path.
- To discover available job IDs across a company's career portal, use [teamtailor/jobs](jobs.md).
- To retrieve the specific form fields required to submit an application, use [teamtailor/application-form](application-form.md).
- Data comes from Teamtailor career sites and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/teamtailor/job.json`](../../../catalog/models/teamtailor/job.json) · Store page: https://www.sandbase.ai/model/teamtailor/job
