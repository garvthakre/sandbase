# JazzHR job boards (applytojob.com) Get Job API: pricing, parameters and code examples

`applytojob/get-job` · data API · JazzHR job boards (applytojob.com) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/jazzhr-job-boards-applytojob-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=applytojob%2Fget-job#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When you have a job_id from list_jobs or search_jobs, or a pasted https://<employer>.applytojob.com/apply/<job_id>/...

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=applytojob%2Fget-job#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=applytojob%2Fget-job#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "applytojob/get-job", "employer": "easeinc", "job_id": "vMHpWDZa3l"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('applytojob/get-job', {'employer': 'easeinc', 'job_id': 'vMHpWDZa3l'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("applytojob/get-job", {
  "employer": "easeinc",
  "job_id": "vMHpWDZa3l"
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
	result, err := c.Run(ctx, "applytojob/get-job", sandbase.Params{
		"employer": "easeinc",
		"job_id": "vMHpWDZa3l",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/applytojob/get-job` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted posting URL https://<employer>.applytojob.com/apply/<job_id>[/<slug>] or the legacy https://<employer>.applytojob.com/apply/jobs/details/<job_id>. Exactly one of url or employer+job_id. Pattern: ^https?://.  |
| `job_id` | string |  | JazzHR board job code from list_jobs/search_jobs items[].job_id or the /apply/<job_id>/<slug> path (e.g. tYWdo4ZyOB). Pattern: ^[A-Za-z0-9]{4,80}$.  |
| `employer` | string |  | The employer's JazzHR subdomain (e.g. vireohealth). Case-insensitive. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]{0,62}$.  |

## Details

This API retrieves details for a single job posting on a JazzHR job board, including role metadata, formatted job descriptions, and application form requirements. It accepts either a direct job posting URL or the combination of the employer's subdomain and the specific job ID.

### Use cases

- Display full job descriptions and employment terms when a user selects a position from search results.
- Check whether an open role permits remote work before routing it to specific talent pools.
- Inspect required application fields and custom screening questions to pre-fill application workflows.
- Extract structured role requirements and compensation details from a pasted applytojob.com job link.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/applytojob/get-job" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"employer": "easeinc", "job_id": "vMHpWDZa3l"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `employer` | string | No | The employer's JazzHR subdomain (e.g. vireohealth). Case-insensitive. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]{0,62}$. |
| `job_id` | string | No | JazzHR board job code from list_jobs/search_jobs items[].job_id or the /apply/<job_id>/<slug> path (e.g. tYWdo4ZyOB). Pattern: ^[A-Za-z0-9]{4,80}$. |
| `url` | string | No | A pasted posting URL https://<employer>.applytojob.com/apply/<job_id>[/<slug>] or the legacy https://<employer>.applytojob.com/apply/jobs/details/<job_id>. Exactly one of url or employer+job_id. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": null,
  "applicant_location_requirements": null,
  "application_fields": [
    {
      "label": "First Name",
      "name": "resumator-firstname-value",
      "options": [],
      "question_id": null,
      "required": true,
      "type": "text"
    }
  ],
  "apply_url": "https://easeinc.applytojob.com/apply/vMHpWDZa3l",
  "base_salary": null,
  "board_url": "https://easeinc.applytojob.com/apply/",
  "date_posted": null,
  "description_html": "Ease is hiring an Account Executive to help manufacturers improve quality, safety, and operational performance through our category-leading plant floor audit...",
  "description_text": "Ease is hiring an Account Executive to help manufacturers improve quality, safety, and operational performance through our category-leading plant floor audit...",
  "employer": "easeinc",
  "employer_name": "Ease Inc",
  "employer_site": "http://www.ease.io",
  "employment_type": "Full Time",
  "employment_type_code": null,
  "experience": "Mid Level",
  "job_id": "vMHpWDZa3l",
  "location": "Remote",
  "observed_at_ms": 1798442038617,
  "recaptcha": true,
  "remote": true,
  "share_url": "https://easeinc.applytojob.com/app/share/vMHpWDZa3l",
  "source": "applytojob.com",
  "title": "Account Executive",
  "unique_job_code": null,
  "url": "https://easeinc.applytojob.com/apply/vMHpWDZa3l",
  "valid_through": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The job title as listed by the employer. |
| `job_id` | The unique JazzHR identifier string for the job posting. |
| `employer` | The employer's JazzHR subdomain identifier. |
| `remote` | Boolean indicating whether the position is classified as remote. |
| `employment_type` | The category of employment, such as Full Time. |
| `description_html` | The complete job description formatted as an HTML string. |
| `description_text` | The plain text version of the job description. |
| `application_fields[]` | List of form inputs and questions required to apply for the position. |
| `application_fields[].name` | The HTML form input field name used when submitting the application. |
| `observed_at_ms` | Unix timestamp in milliseconds when the job data was fetched. |

### Notes

- You must provide exactly one input method: either the full `url` or both `employer` and `job_id`.
- If the requested job is closed, put on hold, or does not exist, the API returns a `not_found` error.
- To discover valid job IDs or employer subdomains, use [applytojob/list-jobs](list-jobs.md) or [applytojob/search-jobs](search-jobs.md).
- Data comes from JazzHR job boards (applytojob.com) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/applytojob/get-job.json`](../../../catalog/models/applytojob/get-job.json) · Store page: https://www.sandbase.ai/model/applytojob/get-job
