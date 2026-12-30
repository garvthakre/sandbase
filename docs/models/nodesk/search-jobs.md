# NoDesk Search Jobs API: pricing, parameters and code examples

`nodesk/search-jobs` · data API · NoDesk · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nodesk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nodesk%2Fsearch-jobs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover current remote jobs by keyword, role, tag or applicant region; the returned slug feeds get_job and the company slug feeds get_company.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nodesk%2Fsearch-jobs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nodesk%2Fsearch-jobs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nodesk/search-jobs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nodesk/search-jobs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nodesk/search-jobs", {});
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
	result, err := c.Run(ctx, "nodesk/search-jobs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nodesk/search-jobs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Zero-based page index (Algolia page).  |
| `query` | string |  | Free-text keywords matched against title, company, role and keywords. Omit or leave empty for all jobs.  |
| `region` | string |  | Exact applicantLocationRegions facet value, e.g. 'Remote - Europe', 'Remote - US', 'Remote - Worldwide', 'Remote - Canada', 'Remote - North America', 'Remote - Latin America', 'Remote - APAC', 'Remote - Africa',…  |
| `category` | string |  | Listing path under /remote-jobs/: a role (engineering, product, design, marketing, sales, customer-support, ...), a tag (python, react, ...), an employment type (full-time, contract), a region (us, europe, canada, ...)…  |
| `hits_per_page` | number |  | Hits per page.  |

## Details

The NoDesk Search Jobs API queries live remote job postings using optional keywords, category slugs, and region facets. It returns paginated results containing job metadata, hiring company details, and location requirements. All parameters are optional, allowing callers to fetch broad listings or filter down to specific roles and territories.

### Use cases

- Find open remote developer positions tagged with a specific language or framework.
- Monitor active job listings that allow applicants based in Europe or Latin America.
- Retrieve job and company slugs to pass into detailed lookup endpoints.
- Build a custom search interface for current remote-first employment openings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nodesk/search-jobs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Listing path under /remote-jobs/: a role (engineering, product, design, marketing, sales, customer-support, ...), a tag (python, react, ...), an employment type (full-time, contract), a region (us, europe, canada, ...) or region/role (europe/engineering). Unknown values yield zero hits. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*(/[a-z0-9]+(-[a-z0-9]+)*)?$. |
| `hits_per_page` | number | No | Hits per page. |
| `page` | number | No | Zero-based page index (Algolia page). |
| `query` | string | No | Free-text keywords matched against title, company, role and keywords. Omit or leave empty for all jobs. |
| `region` | string | No | Exact applicantLocationRegions facet value, e.g. 'Remote - Europe', 'Remote - US', 'Remote - Worldwide', 'Remote - Canada', 'Remote - North America', 'Remote - Latin America', 'Remote - APAC', 'Remote - Africa', 'Remote - EMEA'. The region_counts of any response list the values present. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": null,
  "hits_per_page": 20,
  "observed_at_ms": 1798441358776,
  "page": 0,
  "query": "",
  "records": [
    {
      "company": {
        "name": "CrowdStrike",
        "profile_url": "https://nodesk.co/remote-companies/crowdstrike/",
        "slug": "crowdstrike"
      },
      "date_published": "2026-12-26T04:30:22",
      "employment_types": [
        "Full-Time"
      ],
      "featured": true,
      "keywords": [],
      "locations": [
        "US"
      ],
      "logo_url": "https://nodesk.co/remote-companies/assets/logos/crowdstrike_hu_4c81e12aa95a5daa.jpg",
      "object_id": "62c38873f9c24ea954bde908e582763d",
      "regions": [
        "Remote - US"
      ],
      "role": "Engineering",
      "salary_display": null,
      "slug": "crowdstrike-detection-engineer-iii-falcon-complete-remote",
      "title": "Detection Engineer III, Falcon Complete (Remote)",
      "url": "https://nodesk.co/remote-jobs/crowdstrike-detection-engineer-iii-falcon-complete-remote/"
    }
  ],
  "region": null,
  "region_counts": [
    {
      "count": 194,
      "region": "Remote - US"
    }
  ],
  "source_url": "https://nodesk.co/remote-jobs/",
  "total_hits": 381,
  "total_pages": 20
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].title` | The job listing title as a plain text string. |
| `records[].slug` | Unique URL identifier for the listing, used to query individual job details. |
| `records[].company.slug` | URL identifier for the hiring organization, used to query company profiles. |
| `records[].date_published` | Publication timestamp formatted in ISO 8601 (YYYY-MM-DDTHH:MM:SS). |
| `records[].employment_types[]` | Classification of the position, such as 'Full-Time' or 'Contract'. |
| `records[].regions[]` | Eligible applicant geographic zones, such as 'Remote - US' or 'Remote - Europe'. |
| `records[].salary_display` | Compensation text provided in the listing, or null if no salary was stated. |
| `region_counts[].count` | Number of active job records available matching the corresponding applicant region. |
| `total_hits` | Total count of jobs matching the query and filter criteria across all pages. |
| `total_pages` | Total number of available result pages for the current search parameters. |

### Notes

- Pagination uses a zero-based index via `page`, paired with `hits_per_page` to control batch size.
- The `category` parameter accepts specific slug patterns like single tags, roles, or region/role combinations such as `europe/engineering`.
- Use the returned `records[].slug` to fetch full job descriptions with [nodesk/get-job](get-job.md), or `records[].company.slug` with [nodesk/get-company](get-company.md).
- Data comes from NoDesk and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nodesk/search-jobs.json`](../../../catalog/models/nodesk/search-jobs.json) · Store page: https://www.sandbase.ai/model/nodesk/search-jobs
