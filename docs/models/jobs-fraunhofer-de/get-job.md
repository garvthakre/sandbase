# Fraunhofer jobs Posting Details API: pricing, parameters and code examples

`jobs-fraunhofer-de/get-job` · data API · Fraunhofer jobs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fraunhofer-jobs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=jobs-fraunhofer-de%2Fget-job#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_jobs or list_jobs_by_location, to read the full posting.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=jobs-fraunhofer-de%2Fget-job#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=jobs-fraunhofer-de%2Fget-job#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "jobs-fraunhofer-de/get-job", "job_id": "1443637233"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('jobs-fraunhofer-de/get-job', {'job_id': '1443637233'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("jobs-fraunhofer-de/get-job", {
  "job_id": "1443637233"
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
	result, err := c.Run(ctx, "jobs-fraunhofer-de/get-job", sandbase.Params{
		"job_id": "1443637233",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/jobs-fraunhofer-de/get-job` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Posting URL https://jobs.fraunhofer.de/job/{slug}/{job_id}/. Pattern: ^https?://(www\.)?jobs\.fraunhofer\.de/job/.  |
| `job_id` | string |  | Numeric posting id from a search row, jobmap record or posting URL. Pattern: ^[0-9]{6,12}$.  |

## Details

The Fraunhofer jobs Get Job API returns complete details for a single Fraunhofer job posting, including full text descriptions, HTML content, location details, dates, and application links. It requires either a numeric posting identifier (`job_id`) or the complete posting page URL (`url`). Use this endpoint after discovering job listings to retrieve the full posting content.

### Use cases

- Fetch the full job description in plain text or HTML to display Fraunhofer job details within an internal board.
- Retrieve the direct application URL and language version links for candidates ready to apply.
- Extract structured address and city data to verify employment location specifications.
- Track publication dates and posting freshness using normalized ISO date values.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/jobs-fraunhofer-de/get-job" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"job_id": "1443637233"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `job_id` | string | No | Numeric posting id from a search row, jobmap record or posting URL. Pattern: ^[0-9]{6,12}$. |
| `url` | string | No | Posting URL https://jobs.fraunhofer.de/job/{slug}/{job_id}/. Pattern: ^https?://(www\.)?jobs\.fraunhofer\.de/job/. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "apply_url": "https://jobs.fraunhofer.de/talentcommunity/apply/1443637233/?locale=de_DE",
  "categories": [],
  "city": "Aachen",
  "description_html": "<span class=\"jobdescription\"><p><span style=\"font-size:14.0px\"></span></p><p>Am Fraunhofer-Institut für Produktionstechnologie IPT in Aachen gestalten wir mi...",
  "description_text": "Am Fraunhofer-Institut für Produktionstechnologie IPT in Aachen gestalten wir mit mehr als 450 Mitarbeitenden die Produktion der Zukunft – digital, nachhalti...",
  "hiring_organization": "Fraunhofer-Gesellschaft",
  "industries": [
    "Developer"
  ],
  "job_id": "1443637233",
  "language": "de-DE",
  "observed_at_ms": 1798476504191,
  "other_language_versions": [],
  "posted_on": "2026-12-28",
  "posted_on_text": "28.12.2026",
  "street_address": "Aachen, DE, 52074",
  "title": "Wissenschaftliche*r Mitarbeiter*in Projektmanager*in - Produktionsqualität und Digitalisierung",
  "url": "https://jobs.fraunhofer.de/job/Aachen-Wissenschaftlicher-Mitarbeiterin-Projektmanagerin-Produktionsqualit%C3%A4t-und-Digitalisierung-52074/1443637233/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `job_id` | The unique numeric identifier of the job posting. |
| `title` | The official job title published on the posting page. |
| `city` | The city where the role is located. |
| `street_address` | The full location line, typically formatted with city, country code, and postal code. |
| `description_text` | The complete text of the job description stripped of HTML tags. |
| `description_html` | The raw HTML markup of the job description. |
| `posted_on` | The publication date of the listing formatted as an ISO 8601 date (YYYY-MM-DD). |
| `apply_url` | The direct external link to submit a job application on the Fraunhofer portal. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the job posting was retrieved. |
| `industries[]` | List of industry categories or functional areas associated with the job listing. |

### Notes

- Input `job_id` must be a string of 6 to 12 digits, or provide a full URL matching the pattern `https://jobs.fraunhofer.de/job/{slug}/{job_id}/`.
- This endpoint does not return the specific Fraunhofer institute; capture the institute name from [jobs-fraunhofer-de/search-jobs](search-jobs.md) or [jobs-fraunhofer-de/list-jobs-by-location](list-jobs-by-location.md).
- Invalid or expired job identifiers result in a not found response rather than empty job details.
- Data comes from Fraunhofer jobs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/jobs-fraunhofer-de/get-job.json`](../../../catalog/models/jobs-fraunhofer-de/get-job.json) · Store page: https://www.sandbase.ai/model/jobs-fraunhofer-de/get-job
