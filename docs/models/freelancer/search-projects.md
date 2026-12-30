# Freelancer.com open projects Search Projects API: pricing, parameters and code examples

`freelancer/search-projects` · data API · Freelancer.com open projects · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/freelancer-com-open-projects.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=freelancer%2Fsearch-projects#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Finding freelance work or customer requests on Freelancer.com: projects for a skill or keyword, small fixed-price jobs, German or other language projects, or when the user pastes a freelancer.com/jobs/ page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=freelancer%2Fsearch-projects#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=freelancer%2Fsearch-projects#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "freelancer/search-projects"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('freelancer/search-projects', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("freelancer/search-projects", {});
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
	result, err := c.Run(ctx, "freelancer/search-projects", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/freelancer/search-projects` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternative to query/skills/languages/offset: a pasted freelancer.com/jobs/ search page such as https://www.freelancer.com/jobs/html_css/2/. Pattern: ^https?://(www\.)?freelancer\.com/jobs(/.*)?$.  |
| `limit` | number |  | Projects per page, default 20.  |
| `query` | string |  | Keywords matched against project titles and briefs, e.g. 'crm automation'.  |
| `offset` | number |  | Results to skip; use next_offset from the previous page.  |
| `skills` | array |  | Skill names, slugs or ids from Freelancer.com's skill list, e.g. ['HTML', 'css'] or ['wordpress']. A project matches if it has any of them.  |
| `languages` | array |  | Two-letter codes of the language the project is posted in, e.g. ['de'] for German-language projects.  |
| `budget_max` | number |  | US dollars. Fixed-price projects whose budget range starts at or below this amount (ranges overlap; a $30-$250 project matches 250).  |
| `budget_min` | number |  | US dollars. Fixed-price projects whose budget range reaches at least this amount.  |
| `project_type` | string |  | Fixed-price, hourly, or both (default). Contests are never included.  |
| `hourly_rate_max` | number |  | US dollars per hour, for hourly projects; overlap semantics like budget_max.  |
| `hourly_rate_min` | number |  | US dollars per hour, for hourly projects; overlap semantics like budget_min.  |

## Details

This API returns open projects from Freelancer.com's public job search sorted from newest to oldest, excluding contests. It accepts search keywords, skill identifiers, language codes, project types, and budget or hourly rate thresholds in US dollars, or a direct Freelancer job search URL.

### Use cases

- Monitor newly posted fixed-price or hourly projects matching specific skills like Python or HTML.
- Filter freelance project leads by minimum or maximum budget thresholds in USD.
- Find projects published in specific non-English languages, such as German.
- Extract project listings from a predefined Freelancer job search URL.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/freelancer/search-projects" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `budget_max` | number | No | US dollars. Fixed-price projects whose budget range starts at or below this amount (ranges overlap; a $30-$250 project matches 250). |
| `budget_min` | number | No | US dollars. Fixed-price projects whose budget range reaches at least this amount. |
| `hourly_rate_max` | number | No | US dollars per hour, for hourly projects; overlap semantics like budget_max. |
| `hourly_rate_min` | number | No | US dollars per hour, for hourly projects; overlap semantics like budget_min. |
| `languages` | array<string> | No | Two-letter codes of the language the project is posted in, e.g. ['de'] for German-language projects. |
| `limit` | number | No | Projects per page, default 20. |
| `offset` | number | No | Results to skip; use next_offset from the previous page. |
| `project_type` | string | No | Fixed-price, hourly, or both (default). Contests are never included. |
| `query` | string | No | Keywords matched against project titles and briefs, e.g. 'crm automation'. |
| `skills` | array<string> | No | Skill names, slugs or ids from Freelancer.com's skill list, e.g. ['HTML', 'css'] or ['wordpress']. A project matches if it has any of them. |
| `url` | string | No | Alternative to query/skills/languages/offset: a pasted freelancer.com/jobs/ search page such as https://www.freelancer.com/jobs/html_css/2/. Pattern: ^https?://(www\.)?freelancer\.com/jobs(/.*)?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "filters": {
    "budget_max": null,
    "budget_min": null,
    "hourly_rate_max": null,
    "hourly_rate_min": null,
    "languages": [],
    "project_type": "any",
    "query": null,
    "skills": []
  },
  "how_to_reply": "Bids are placed on the project page by a signed-in Freelancer.com account; the buyer reads bids and messages there. Freelancer.com shows no buyer contact det...",
  "next_offset": 20,
  "observed_at_ms": 1798436682039,
  "offset": 0,
  "projects": [
    {
      "average_bid": 10,
      "bid_count": 5,
      "budget": {
        "currency": "USD",
        "formatted": "$8 - $13 / hr",
        "max": 13,
        "min": 8,
        "per": "hour"
      },
      "description": "I need help writing or rewriting content to make it clear, polished, and ready to use. I will provide the existing text, notes, or source material along with...",
      "featured": false,
      "id": 40886293,
      "local": false,
      "nda": false,
      "payment_verified": false,
      "sealed": false,
      "skills": [
        {
          "id": 174,
          "name": "Article Writing",
          "slug": "article-writing"
        }
      ],
      "time_left": "6 days left",
      "title": "Writing and Rewriting Support",
      "type": "hourly",
      "urgent": false,
      "url": "https://www.freelancer.com/projects/article-writing/writing-rewriting-support"
    }
  ],
  "source": "Freelancer.com public job search and project pages",
  "total": 3648
}
```

### Response fields

| Field | Meaning |
|---|---|
| `projects[].id` | Unique numeric identifier for the Freelancer.com project. |
| `projects[].title` | Headline title of the project posting. |
| `projects[].type` | Billing structure of the project, indicating either 'fixed' or 'hourly'. |
| `projects[].budget.formatted` | Human-readable budget or rate range in USD, including billing frequency. |
| `projects[].bid_count` | Total number of bids submitted to the project at query time. |
| `projects[].average_bid` | Average bid amount placed by freelancers in USD. |
| `projects[].payment_verified` | Boolean flag indicating whether the project poster's payment method is verified. |
| `projects[].skills[].name` | Display name of a required or tagged skill on the project. |
| `next_offset` | Offset integer to supply in the next request to fetch subsequent results. |
| `total` | Total number of open projects matching the query filters. |

### Notes

- Pagination is controlled using `limit` and `offset`; pass `next_offset` from the response to fetch the next page.
- The search cannot filter by buyer country and listings do not include posting timestamps; use [freelancer/get-project](get-project.md) with `projects[].id` to retrieve full client and project details.
- When a search has no matching listings, the API returns an empty `projects` array with `count` set to 0.
- You can supply a full URL matching `^https?://(www\.)?freelancer\.com/jobs(/.*)?$` in the `url` parameter instead of setting `query`, `skills`, or `languages` manually.
- Data comes from Freelancer.com open projects and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/freelancer/search-projects.json`](../../../catalog/models/freelancer/search-projects.json) · Store page: https://www.sandbase.ai/model/freelancer/search-projects
