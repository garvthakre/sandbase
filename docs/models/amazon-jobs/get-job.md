# Amazon Jobs Posting Details API: pricing, parameters and code examples

`amazon-jobs/get-job` · data API · Amazon Jobs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-jobs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-jobs%2Fget-job#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading the full description and qualifications of a specific Amazon Jobs posting ID.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-jobs%2Fget-job#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-jobs%2Fget-job#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-jobs/get-job", "job_id": "10526510"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-jobs/get-job', {'job_id': '10526510'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-jobs/get-job", {
  "job_id": "10526510"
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
	result, err := c.Run(ctx, "amazon-jobs/get-job", sandbase.Params{
		"job_id": "10526510",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-jobs/get-job` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `job_id` | string | yes | Amazon Jobs ICIMS ID (e.g. 10526510) or UUID. Pattern: ^[A-Za-z0-9-]+$.  |

## Details

This API retrieves full details for a specific Amazon job posting using its unique identifier. It returns the job title, company entity, location breakdown, full role descriptions, required and preferred qualifications, and direct application links. The endpoint requires a single job identifier string.

### Use cases

- Displaying the full role description and application link on an external job aggregation board.
- Evaluating candidate resumes against required and preferred qualification criteria for a specific role.
- Tracking status and content updates for specific Amazon job postings over time.
- Enriching internal recruitment databases with standardized Amazon job metadata and team assignments.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-jobs/get-job" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"job_id": "10526510"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `job_id` | string | Yes | Amazon Jobs ICIMS ID (e.g. 10526510) or UUID. Pattern: ^[A-Za-z0-9-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "apply_url": "https://account.amazon.jobs/jobs/10526510/apply",
  "basic_qualifications": "- 3+ years of non-internship professional software development experience<br/>- 2+ years of non-internship design or architecture (design patterns, reliabili...",
  "business_category": "alexa-and-amazon-devices",
  "city": "Redmond",
  "company_name": "Amazon Kuiper Manufacturing Enterprises LLC",
  "country_code": "USA",
  "description": "Leo is an initiative to launch a constellation of Low Earth Orbit satellites that will provide low-latency, high-speed broadband connectivity to unserved and...",
  "description_short": "Leo is an initiative to launch a constellation of Low Earth Orbit satellites that will provide low-latency, high-speed broadband connectivity to unserved and...",
  "id": "f35e65a5-b42d-4406-b5bd-b8d65e9587a1",
  "id_icims": "10526510",
  "job_category": "Software Development",
  "job_family": "Software Development",
  "location": "US, WA, Redmond",
  "normalized_location": "Redmond, Washington, USA",
  "posted_date": "September  2, 2026",
  "preferred_qualifications": "- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operat...",
  "schedule_type": "full-time",
  "source_url": "https://www.amazon.jobs/en/search.json?base_query=10526510&result_limit=5",
  "state": "WA",
  "team": null,
  "title": "Software Development Engineer, Leo Software",
  "updated_time": "23 days",
  "url": "https://www.amazon.jobs/en/jobs/10526510/software-development-engineer-leo-software"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id_icims` | The numeric Amazon Jobs ICIMS identifier for the position. |
| `title` | The official job title for the posting. |
| `description` | The full text description of the role, team, and position responsibilities. |
| `basic_qualifications` | Minimum required candidate qualifications, returned as an HTML string with line break tags. |
| `preferred_qualifications` | Desired but optional candidate qualifications, returned as an HTML string with line break tags. |
| `normalized_location` | Standardized location string showing city, state or province, and country. |
| `posted_date` | The date the job posting was published, formatted as Month Day, Year. |
| `apply_url` | Direct URL to Amazon's candidate application portal for this position. |

### Notes

- The `job_id` parameter accepts either an ICIMS numeric string or a UUID matching the pattern `^[A-Za-z0-9-]+$`.
- Job identifiers can be obtained by querying [amazon-jobs/search-jobs](search-jobs.md).
- Text fields such as `basic_qualifications` and `preferred_qualifications` contain raw HTML tags such as `<br/>` that may require parsing before display.
- Data comes from Amazon Jobs and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-jobs/get-job.json`](../../../catalog/models/amazon-jobs/get-job.json) · Store page: https://www.sandbase.ai/model/amazon-jobs/get-job
