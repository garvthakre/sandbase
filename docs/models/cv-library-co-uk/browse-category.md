# CV-Library UK Browse Category API: pricing, parameters and code examples

`cv-library-co-uk/browse-category` · data API · CV-Library UK · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cv-library-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cv-library-co-uk%2Fbrowse-category#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Listing UK jobs from a canonical CV-Library role or sector landing page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cv-library-co-uk%2Fbrowse-category#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cv-library-co-uk%2Fbrowse-category#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cv-library-co-uk/browse-category", "slug": "software-engineer"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cv-library-co-uk/browse-category', {'slug': 'software-engineer'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cv-library-co-uk/browse-category", {
  "slug": "software-engineer"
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
	result, err := c.Run(ctx, "cv-library-co-uk/browse-category", sandbase.Params{
		"slug": "software-engineer",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cv-library-co-uk/browse-category` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1).  |
| `slug` | string | yes | Category or role slug (e.g. 'software-engineer').  |

## Details

This API retrieves live job postings from canonical CV-Library UK role and sector landing pages. It takes a category or role slug and an optional page number to return paginated job listings with employer details, location, and salary data. Slugs without active listings return an empty items list with a total result count of zero.

### Use cases

- Aggregating live UK job openings across specific industry sectors like IT, healthcare, or finance.
- Monitoring hiring demand and employer types for targeted job roles such as software engineers.
- Powering vertical job boards with category-specific postings filtered by canonical slugs.
- Collecting job IDs to fetch comprehensive job details through downstream endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cv-library-co-uk/browse-category" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "software-engineer"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page number (default 1). |
| `slug` | string | Yes | Category or role slug (e.g. 'software-engineer'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "has_more": true,
  "items": [
    {
      "applications": 0,
      "apply_type": "external",
      "categories": [
        "IT"
      ],
      "contract": [
        "Permanent"
      ],
      "county": "Greater London",
      "description": "White Collar Factory (95009), United Kingdom, London, London Staff Software Engineer Job Title: Staff Software Development Engineer - Services Location: Lond...",
      "employer": "Capital One UK",
      "employer_type": "Corporate",
      "id": "225964260",
      "location_display": "EC1Y 8AF",
      "location_name": "Bunhill, Greater London",
      "posted": "2026-12-28T01:04:08Z",
      "salary_currency": null,
      "salary_max": null,
      "salary_min": null,
      "salary_period": null,
      "state": "England",
      "title": "Staff Software Engineer",
      "url": "https://www.cv-library.co.uk/job/225964260"
    }
  ],
  "page": 1,
  "page_title": "Software Engineer jobs",
  "returned": 20,
  "total_results": 3246,
  "url": "https://www.cv-library.co.uk/software-engineer-jobs"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_results` | Total number of live job postings available under the specified category slug. |
| `has_more` | Boolean flag indicating whether further pages of results exist. |
| `items[].id` | Unique numeric identifier string for the specific job posting. |
| `items[].title` | Job title advertised on the listing. |
| `items[].employer` | Name of the hiring organization or recruiting agency. |
| `items[].employer_type` | Classification of the poster, such as Corporate or Recruitment Agency. |
| `items[].posted` | Publication date and time formatted as an ISO 8601 UTC timestamp. |
| `items[].salary_min` | Minimum advertised salary value as an integer, or null if undisclosed. |
| `items[].salary_period` | Pay frequency for the advertised salary, such as 'annum'. |
| `items[].apply_type` | Application handling route, such as 'external' or 'email'. |

### Notes

- Pagination uses 1-based indexing via the `page` parameter, defaulting to 1 and returning up to 20 items per page.
- If a provided `slug` has no active vacancies, the endpoint returns an empty `items` array with `total_results` set to 0.
- You can pass the `items[].id` value into [cv-library-co-uk/get-job](get-job.md) to retrieve the complete job posting description.
- Data comes from CV-Library UK and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cv-library-co-uk/browse-category.json`](../../../catalog/models/cv-library-co-uk/browse-category.json) · Store page: https://www.sandbase.ai/model/cv-library-co-uk/browse-category
