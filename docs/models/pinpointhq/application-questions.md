# Pinpoint careers sites Application Questions API: pricing, parameters and code examples

`pinpointhq/application-questions` · data API · Pinpoint careers sites · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pinpoint-careers-sites.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pinpointhq%2Fapplication-questions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When you have a posting_uuid or job_id (from postings) or a pasted posting URL and need the application fields a candidate must answer.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pinpointhq%2Fapplication-questions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pinpointhq%2Fapplication-questions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pinpointhq/application-questions", "employer": "hirasmus", "posting_uuid": "46baecd6-8355-4a10-829b-7b7d75667686"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pinpointhq/application-questions', {'employer': 'hirasmus', 'posting_uuid': '46baecd6-8355-4a10-829b-7b7d75667686'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pinpointhq/application-questions", {
  "employer": "hirasmus",
  "posting_uuid": "46baecd6-8355-4a10-829b-7b7d75667686"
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
	result, err := c.Run(ctx, "pinpointhq/application-questions", sandbase.Params{
		"employer": "hirasmus",
		"posting_uuid": "46baecd6-8355-4a10-829b-7b7d75667686",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pinpointhq/application-questions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted posting URL https://<employer>.pinpointhq.com/<locale>/postings/<uuid> or /<locale>/jobs/<job_id>. Pattern: ^https?://.  |
| `job_id` | string |  | Numeric job id from postings items[].job_id. Pattern: ^[0-9]{1,20}$.  |
| `locale` | string |  | Careers-site locale path segment; only the locales the employer enabled resolve (hirasmus, impruvon: en). Default en; a pasted url's locale wins. Pattern: ^[a-z]{2}(-[A-Za-z]{2})?$.  |
| `employer` | string |  | The employer's Pinpoint subdomain slug (e.g. hirasmus). Case-insensitive. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]{0,62}$.  |
| `posting_uuid` | string |  | Posting uuid from postings items[].posting_uuid. One of posting_uuid or job_id with employer, or url alone. Pattern: ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$.  |

## Details

This API retrieves the specific screener and demographic application questions for a single job posting on a Pinpoint career site. It returns field types, input constraints, question text, and valid option choices. Requests require either a direct posting URL or an employer slug paired with either a posting UUID or numeric job ID.

### Use cases

- Pre-fetching required application questions to display inside an external job board or applicant portal.
- Validating candidate responses against input types and multiselect bounds before form submission.
- Mapping equal-opportunity demographic questions to standard internal compliance categories.
- Auditing whether a job listing requires specific screener criteria, such as work authorization or location constraints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pinpointhq/application-questions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"employer": "hirasmus", "posting_uuid": "46baecd6-8355-4a10-829b-7b7d75667686"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `employer` | string | No | The employer's Pinpoint subdomain slug (e.g. hirasmus). Case-insensitive. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]{0,62}$. |
| `job_id` | string | No | Numeric job id from postings items[].job_id. Pattern: ^[0-9]{1,20}$. |
| `locale` | string | No | Careers-site locale path segment; only the locales the employer enabled resolve (hirasmus, impruvon: en). Default en; a pasted url's locale wins. Pattern: ^[a-z]{2}(-[A-Za-z]{2})?$. |
| `posting_uuid` | string | No | Posting uuid from postings items[].posting_uuid. One of posting_uuid or job_id with employer, or url alone. Pattern: ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$. |
| `url` | string | No | A pasted posting URL https://<employer>.pinpointhq.com/<locale>/postings/<uuid> or /<locale>/jobs/<job_id>. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "demographic_questions": [
    {
      "id": "151349",
      "max_selections": null,
      "min_selections": null,
      "options": [
        {
          "label": "Male",
          "value": "965418"
        }
      ],
      "question": "Gender",
      "required": false,
      "text": null,
      "type": "select"
    }
  ],
  "employer": "hirasmus",
  "job_id": null,
  "locale": "en",
  "observed_at_ms": 1798442084114,
  "posting_uuid": "46baecd6-8355-4a10-829b-7b7d75667686",
  "schema_version": "1.0",
  "screener_questions": [
    {
      "id": "1439989",
      "max_selections": null,
      "min_selections": null,
      "options": [
        {
          "label": "Yes",
          "value": "1"
        }
      ],
      "question": "The salary range for this role is $160,000-$175,000 annually. Do you confirm you're comfortable proceeding within this range?",
      "required": true,
      "text": null,
      "type": "select"
    }
  ],
  "source": "pinpointhq.com",
  "source_url": "https://hirasmus.pinpointhq.com/en/postings/46baecd6-8355-4a10-829b-7b7d75667686/questions"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `screener_questions[]` | List of role-specific screening questions configured by the employer. |
| `screener_questions[].id` | Unique string identifier for the specific screener question. |
| `screener_questions[].type` | Input field type for the answer, such as select or multiselect. |
| `screener_questions[].question` | The main prompt or label text shown to the applicant. |
| `screener_questions[].required` | Boolean flag indicating whether the applicant must answer the question to submit. |
| `screener_questions[].options[]` | Array of selectable choices available for select or multiselect question types. |
| `screener_questions[].min_selections` | Minimum number of options an applicant must choose for multiselect inputs, or null if unconstrained. |
| `demographic_questions[]` | List of optional equal-opportunity and demographic questions, such as gender or ethnicity. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the questions were retrieved. |
| `source_url` | Full URL of the Pinpoint questions endpoint where the data was gathered. |

### Notes

- Standard identity fields such as applicant name, email, phone number, and CV file upload are not returned in this payload.
- You can identify the target role using a full `url`, or by providing `employer` alongside either a `posting_uuid` or `job_id` obtained from [pinpointhq/postings](postings.md).
- Locales default to `en`, but if you provide a full `url`, the locale defined within the URL path takes precedence.
- Data comes from Pinpoint careers sites and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pinpointhq/application-questions.json`](../../../catalog/models/pinpointhq/application-questions.json) · Store page: https://www.sandbase.ai/model/pinpointhq/application-questions
