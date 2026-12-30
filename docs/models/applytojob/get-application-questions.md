# JazzHR job boards (applytojob.com) Get Application Questions API: pricing, parameters and code examples

`applytojob/get-application-questions` · data API · JazzHR job boards (applytojob.com) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/jazzhr-job-boards-applytojob-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=applytojob%2Fget-application-questions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

The cheapest way to learn what an application requires beyond the standard contact and resume fields; ids match the resumator-questionnaire[<id>] fields get_job lists.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=applytojob%2Fget-application-questions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=applytojob%2Fget-application-questions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "applytojob/get-application-questions", "employer": "easeinc", "job_id": "vMHpWDZa3l"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('applytojob/get-application-questions', {'employer': 'easeinc', 'job_id': 'vMHpWDZa3l'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("applytojob/get-application-questions", {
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
	result, err := c.Run(ctx, "applytojob/get-application-questions", sandbase.Params{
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

Same call via the path form: `POST /v1/api/applytojob/get-application-questions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted posting URL on <employer>.applytojob.com. Exactly one of url or employer+job_id. Pattern: ^https?://.  |
| `job_id` | string |  | JazzHR board job code (e.g. tYWdo4ZyOB). Pattern: ^[A-Za-z0-9]{4,80}$.  |
| `employer` | string |  | The employer's JazzHR subdomain (e.g. vireohealth). Case-insensitive. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]{0,62}$.  |

## Details

This API retrieves screener and demographic questions configured for a specific JazzHR job posting. It provides field requirements, question types, and available answer options beyond baseline resume fields. Requests accept either a full job posting URL or an employer subdomain paired with a job ID.

### Use cases

- Pre-fill custom screener fields in automated job application workflows.
- Validate applicant profile completeness against required job questions before submission.
- Map custom employer question IDs to standardized applicant data schemas.
- Audit hiring requirements and demographic data collection across open postings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/applytojob/get-application-questions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"employer": "easeinc", "job_id": "vMHpWDZa3l"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `employer` | string | No | The employer's JazzHR subdomain (e.g. vireohealth). Case-insensitive. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]{0,62}$. |
| `job_id` | string | No | JazzHR board job code (e.g. tYWdo4ZyOB). Pattern: ^[A-Za-z0-9]{4,80}$. |
| `url` | string | No | A pasted posting URL on <employer>.applytojob.com. Exactly one of url or employer+job_id. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 7,
  "demographic_questions": [],
  "employer": "easeinc",
  "job_id": "vMHpWDZa3l",
  "job_url": "https://easeinc.applytojob.com/apply/vMHpWDZa3l",
  "observed_at_ms": 1798442030819,
  "schema_version": "1.0",
  "screener_questions": [
    {
      "format": null,
      "id": "resumator-address-value",
      "options": [],
      "question": "Address",
      "required": false,
      "type": "text"
    }
  ],
  "source": "applytojob.com",
  "source_url": "https://easeinc.applytojob.com/apply/get/questions/vMHpWDZa3l"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of application questions returned across all question sections. |
| `employer` | The unique subdomain identifier of the hiring organization on JazzHR. |
| `job_id` | The alphanumeric identifier code for the specific job posting. |
| `screener_questions[].id` | The unique identifier string for the question, matching the form field name. |
| `screener_questions[].question` | The prompt or label displayed to the applicant. |
| `screener_questions[].type` | The input data type expected for the answer, such as text. |
| `screener_questions[].required` | A boolean flag indicating whether the question must be answered to submit the application. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the question schema was fetched. |

### Notes

- Requests require either a direct posting `url` or both `employer` and `job_id` parameters.
- When a job ID is invalid or closed, the endpoint verifies the posting page and returns a not_found status instead of an empty list.
- The question IDs match questionnaire form fields found on full posting pages retrieved via [applytojob/get-job](get-job.md).
- Data comes from JazzHR job boards (applytojob.com) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/applytojob/get-application-questions.json`](../../../catalog/models/applytojob/get-application-questions.json) · Store page: https://www.sandbase.ai/model/applytojob/get-application-questions
