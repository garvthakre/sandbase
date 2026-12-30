# Teamtailor career sites Application Form API: pricing, parameters and code examples

`teamtailor/application-form` · data API · Teamtailor career sites · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/teamtailor-career-sites.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=teamtailor%2Fapplication-form#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To see what an applicant must provide for a job (fields, CV requirement, screening questions, consents) or to verify the application fields for a role.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=teamtailor%2Fapplication-form#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=teamtailor%2Fapplication-form#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "teamtailor/application-form", "job_id": "8426617", "tenant": "cameramatics-1639649453"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('teamtailor/application-form', {'job_id': '8426617', 'tenant': 'cameramatics-1639649453'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("teamtailor/application-form", {
  "job_id": "8426617",
  "tenant": "cameramatics-1639649453"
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
	result, err := c.Run(ctx, "teamtailor/application-form", sandbase.Params{
		"job_id": "8426617",
		"tenant": "cameramatics-1639649453",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/teamtailor/application-form` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted job URL https://<tenant>.teamtailor.com/jobs/<job_id>[-<slug>][/applications/new]. Exactly one of url or tenant+job_id. Pattern: ^https?://.  |
| `job_id` | string |  | Numeric job id (identifier.value / the leading number of the job URL slug, e.g. 8426617). The full <id>-<slug> form is accepted too. Pattern: ^[0-9]{1,20}(-[A-Za-z0-9-]*)?$.  |
| `tenant` | string |  | The employer's Teamtailor tenant: the subdomain of https://<tenant>.teamtailor.com (e.g. cameramatics-1639649453, career, oatly). Case-insensitive. Career sites served on an employer's own domain are not accepted; use…  |

## Details

This API retrieves the public application form configuration for a specific job opening on a Teamtailor career site. It returns candidate input fields, selectable office locations, and screening questions along with their types and requirement flags. Requests require either a direct application URL or the tenant identifier paired with the job ID.

### Use cases

- Auditing mandatory candidate fields and screening questions for a specific job opening.
- Prefilling candidate application interfaces by mapping required inputs and allowed choices.
- Checking whether a role requires a specific office location selection during submission.
- Validating screening question formats such as text, number, or multiple-choice inputs before candidate intake.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/teamtailor/application-form" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"job_id": "8426617", "tenant": "cameramatics-1639649453"}'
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
  "action": "https://cameramatics-1639649453.teamtailor.com/applications",
  "fields": [
    {
      "input_type": "text",
      "label": "First name",
      "name": "candidate[first_name]",
      "required": true
    }
  ],
  "form_url": "https://cameramatics-1639649453.teamtailor.com/jobs/8426617/applications/new",
  "job_id": 8426617,
  "locations": [
    {
      "location_id": 252380,
      "name": "Portugal"
    }
  ],
  "locations_required": true,
  "method": "post",
  "observed_at_ms": 1798442067294,
  "questions": [
    {
      "choices": [
        {
          "label": "Portugal",
          "value": "1"
        }
      ],
      "description": null,
      "label": "Which country are you currently based in?",
      "multiple": false,
      "position": 0,
      "question_id": 6145546,
      "required": true,
      "type": "choice",
      "uuid": "1c533fdb-d7eb-44dc-8b3c-e2f87b6e8f5c"
    }
  ],
  "source": "teamtailor.com",
  "source_url": "https://cameramatics-1639649453.teamtailor.com/jobs/8426617/applications/new",
  "tenant": "cameramatics-1639649453",
  "tenant_url": "https://cameramatics-1639649453.teamtailor.com"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `action` | The destination URL where the application form submits candidate data. |
| `fields[].name` | The HTTP form parameter name for the candidate input, such as candidate[email]. |
| `fields[].required` | Boolean flag indicating whether the candidate input field must be provided. |
| `locations[].location_id` | The integer identifier for a selectable job location. |
| `locations_required` | Boolean flag indicating whether the applicant must pick at least one location. |
| `questions[].type` | The input type of the screening question, such as choice, text, or number. |
| `questions[].choices[].value` | The internal string value submitted when selecting this specific question option. |
| `questions[].required` | Boolean flag showing whether answering the screening question is mandatory. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the form data was fetched. |

### Notes

- You must supply either the full `url` or both `tenant` and `job_id`; custom employer domains are not supported in place of the tenant subdomain.
- This endpoint is strictly read-only and inspects form parameters without submitting applications.
- To read the job description, requirements, or department metadata instead of form fields, use the [teamtailor/job](job.md) API.
- Data comes from Teamtailor career sites and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/teamtailor/application-form.json`](../../../catalog/models/teamtailor/application-form.json) · Store page: https://www.sandbase.ai/model/teamtailor/application-form
