# Hirebase Jobs Neural Search API: pricing, parameters and code examples

`hirebase/jobs-neural-search` · data API · Hirebase · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hirebase.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hirebase%2Fjobs-neural-search#inspect)

**Price:** variable (reference: $0.08) · **Modes:** sync

Find jobs by meaning from a free-text description, from jobs you already have, or from a resume, optionally with hard filters.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.008 * Math.max(1.0, Math.min(100.0, (output.data?.jobs != nil ? len(output.data.jobs) : 10) * 1.0)))`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hirebase%2Fjobs-neural-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hirebase%2Fjobs-neural-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hirebase/jobs-neural-search", "query": "Software Engineer", "limit": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hirebase/jobs-neural-search', {'query': 'Software Engineer', 'limit': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hirebase/jobs-neural-search", {
  "query": "Software Engineer",
  "limit": 10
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
	result, err := c.Run(ctx, "hirebase/jobs-neural-search", sandbase.Params{
		"query": "Software Engineer",
		"limit": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hirebase/jobs-neural-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page number, from 1.  |
| `limit` | number |  | Jobs per page, 1 to 100. Defaults to 10. Each job returned costs 4 credits.  |
| `query` | string |  | Free-text description of the job wanted, matched by meaning, such as "remote ML infra role at an early-stage startup".  |
| `job_ids` | array |  | Hirebase job ids to find jobs similar to.  |
| `lexical` | object |  | Hard filters applied with the semantic match, in the jobs/search filter shape, such as {"job_titles": ["Data Engineer"], "location_types": ["Remote"], "days_ago": 30}. Set page and limit at the top level, not inside…  |
| `embedding` | array |  | A 768-number embedding to match jobs against, such as result.embedding from resumes/embed.  |
| `score_threshold` | number |  | Minimum similarity, 0 to 1.  |

## Details

This API performs semantic searches across live job postings from company career sites. It accepts a natural-language text query, existing job IDs, or a 768-dimension vector embedding, along with optional lexical filters. Results are returned ordered by semantic similarity alongside pagination metadata.

### Use cases

- Match candidates to open roles by querying with vector embeddings generated from resumes.
- Find conceptually similar jobs using existing Hirebase job IDs as reference points.
- Search for roles using complex conceptual queries like 'early-stage startup founding engineer' instead of rigid keywords.
- Filter semantic search results by specific constraints such as job titles, location types, or publication dates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hirebase/jobs-neural-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Software Engineer", "limit": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Free-text description of the job wanted, matched by meaning, such as "remote ML infra role at an early-stage startup". |
| `job_ids` | array<string> | No | Hirebase job ids to find jobs similar to. |
| `embedding` | array<number> | No | A 768-number embedding to match jobs against, such as result.embedding from resumes/embed. |
| `score_threshold` | number | No | Minimum similarity, 0 to 1. |
| `lexical` | object | No | Hard filters applied with the semantic match, in the jobs/search filter shape, such as {"job_titles": ["Data Engineer"], "location_types": ["Remote"], "days_ago": 30}. Set page and limit at the top level, not inside lexical. Passing job_titles narrows the search and cuts the wait to about 10 seconds. |
| `page` | number | No | Page number, from 1. |
| `limit` | number | No | Jobs per page, 1 to 100. Defaults to 10. Each job returned costs 4 credits. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "jobs": [
    {
      "_id": "6b2c33da1e50484cca726d65",
      "application_link": "https://recruitingbypaycor.com/career/JobIntroduction.action?clientId=8a7883d07acff70f017ad01dafc00000&id=8a78839ea2397fdc01a29d47a2147020",
      "benefits": null,
      "benefits_score": 4.1,
      "company_data": {},
      "company_link": null,
      "company_logo": null,
      "company_name": "z_Greendale Community College",
      "company_slug": "z-greendale-community-college-new-york-ny-949260",
      "compensation_value_score": 5.7,
      "contact_email": null,
      "contact_phone": null,
      "coolness_score": 5.3,
      "date_posted": "2026-12-22",
      "description": "<h2>Role Overview</h2><p>Software Engineer role on a dynamic team in Los Angeles, CA. The role designs, develops and maintains high-quality software solution...",
      "description_raw": null,
      "education_level": "Bachelor's degree",
      "equity": null,
      "experience_level": null,
      "expired": null,
      "first_ingested": "2026-12-23T20:49:29.410000",
      "flexibility_score": 3.9,
      "ghost_reasons": [],
      "ghost_score": 0,
      "growth_score": 5.3,
      "impact_autonomy_score": 6,
      "job_board": "paycor",
      "job_board_link": "https://recruitingbypaycor.com/career/CareerHome.action?clientId=8a7883d07acff70f017ad01dafc00000",
      "job_categories": [
        "Engineering Jobs"
      ],
      "job_slug": "software-engineer-611ac1ca",
      "job_title": "Software Engineer",
      "job_title_en": null,
      "job_type": "Full Time",
      "language": "en",
      "location_raw": "Los Angeles, CA, United States",
      "location_type": "In-Person",
      "locations": [
        {
          "address": "Los Angeles, Los Angeles County, California, United States",
          "bbox": [
            33.659541
          ],
          "city": "Los Angeles",
          "coordinates": {
            "coordinates": [
              -118.242766
            ],
            "type": "Point"
          },
          "country": "United States",
          "region": "California"
        }
      ],
      "meta_completeness": false,
      "meta_targetability": null,
      "offers_equity": null
    }
  ],
  "limit": 10,
  "page": 1,
  "total_count": 1000,
  "total_pages": 100
}
```

### Response fields

| Field | Meaning |
|---|---|
| `jobs[]._id` | Unique alphanumeric identifier for the job posting. |
| `jobs[].application_link` | Direct URL to apply for the position on the host applicant tracking system or career portal. |
| `jobs[].company_name` | Name of the hiring company. |
| `jobs[].date_posted` | Date the job posting was published, formatted as YYYY-MM-DD. |
| `jobs[].description` | Full text of the job description, containing HTML markup. |
| `jobs[].requirements_summary` | Plain-text summary of education, experience, and skill requirements for the position. |
| `jobs[].locations[].city` | City name where the job is located. |
| `jobs[].technologies[]` | Specific programming languages, frameworks, or tools extracted from the job post. |
| `jobs[].yoe_range.min` | Minimum years of experience required for the role, expressed as an integer. |
| `total_count` | Total number of job postings matching the query and filters across all pages. |

### Notes

- Requests take 15 to 25 seconds to complete, but providing specific job titles inside the `lexical` object reduces the response time to around 10 seconds.
- Pagination is configured via the top-level `page` and `limit` parameters, with `limit` supporting between 1 and 100 jobs per page.
- Individual matches do not include a similarity score; supply a `score_threshold` between 0 and 1 to set a minimum similarity cutoff.
- For standard keyword and attribute filtering without semantic search, use [hirebase/jobs-search](jobs-search.md) for faster responses.
- Data comes from Hirebase and is returned as the source publishes it.

### Pricing

$0.008 per job returned, up to 100 per call ($0.8). Failed calls are not charged.

---
Machine-readable: [`catalog/models/hirebase/jobs-neural-search.json`](../../../catalog/models/hirebase/jobs-neural-search.json) · Store page: https://www.sandbase.ai/model/hirebase/jobs-neural-search
