# Himalayas Remote Jobs Role Search API: pricing, parameters and code examples

`himalayas/search-jobs` · data API · Himalayas Remote Jobs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/himalayas-remote-jobs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=himalayas%2Fsearch-jobs#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Searching remote tech roles on Himalayas by skill, title, or company keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=himalayas%2Fsearch-jobs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=himalayas%2Fsearch-jobs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "himalayas/search-jobs", "query": "rust"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('himalayas/search-jobs', {'query': 'rust'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("himalayas/search-jobs", {
  "query": "rust"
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
	result, err := c.Run(ctx, "himalayas/search-jobs", sandbase.Params{
		"query": "rust",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/himalayas/search-jobs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1).  |
| `sort` | string |  | relevant (Himalayas' default ranking) or recent (newest first by publication date).  |
| `limit` | number |  | Maximum items to return from the page (default 20, max 20).  |
| `query` | string | yes | Search query string (e.g. rust, frontend, product manager).  |
| `country` | string |  | Filter by one country name or ISO code (e.g. India or IN). Regions such as Europe are refused; use worldwide for worldwide roles.  |
| `seniority` | string |  | Filter by seniority: Entry-level, Mid-level, Senior, Manager, Director or Executive; several may be joined by commas. Other values such as Junior are refused.  |
| `worldwide` | boolean |  | Restrict to worldwide remote roles when true.  |
| `continuation` | string |  | Opaque page cursor from a previous page.  |
| `employment_type` | string |  | Filter by employment type: Full Time, Part Time, Contractor, Temporary, Intern, Volunteer or Other; several may be joined by commas. Other values such as Internship are refused.  |

## Details

This API searches remote job postings on Himalayas using a free-text query with optional filters for country, employment type, seniority, and global availability. It returns a paginated list of matching job records containing company information, descriptions, salary details, and geographic restrictions.

### Use cases

- Find open remote positions that match specific programming languages or technical skill keywords.
- Filter remote engineering roles by specific seniority tiers like Senior or Manager.
- Discover remote opportunities that are strictly open to applicants worldwide without regional constraints.
- Track newly published remote vacancies from specific employers using company name queries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/himalayas/search-jobs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "rust"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque page cursor from a previous page. |
| `country` | string | No | Filter by one country name or ISO code (e.g. India or IN). Regions such as Europe are refused; use worldwide for worldwide roles. |
| `employment_type` | string | No | Filter by employment type: Full Time, Part Time, Contractor, Temporary, Intern, Volunteer or Other; several may be joined by commas. Other values such as Internship are refused. |
| `limit` | number | No | Maximum items to return from the page (default 20, max 20). |
| `page` | number | No | 1-based page number (default 1). |
| `query` | string | Yes | Search query string (e.g. rust, frontend, product manager). |
| `seniority` | string | No | Filter by seniority: Entry-level, Mid-level, Senior, Manager, Director or Executive; several may be joined by commas. Other values such as Junior are refused. |
| `sort` | string | No | relevant (Himalayas' default ranking) or recent (newest first by publication date). |
| `worldwide` | boolean | No | Restrict to worldwide remote roles when true. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "application_link": "https://himalayas.app/companies/yd-talent-solutions/jobs/senior-rust-developer-india-remote?utm_source=api",
      "categories": [
        "Rust-Developer"
      ],
      "company_logo": null,
      "company_name": "YD Talent Solutions",
      "company_slug": "yd-talent-solutions",
      "currency": "INR",
      "description_html": "About our client: Our client is revolutionizing network management by bringing Software-Defined Wide Area Networking (SDWAN) and Secure Access Service Edge (...",
      "employment_type": "Full Time",
      "excerpt": "About our client: Our client is revolutionizing network management by bringing Software-Defined Wide Area Networking (SDWAN) and Secure Access Service Edge (...",
      "expiry_date": 1802537176,
      "guid": "https://himalayas.app/companies/yd-talent-solutions/jobs/senior-rust-developer-india-remote",
      "location_restrictions": [
        "India"
      ],
      "max_salary": null,
      "min_salary": null,
      "parent_categories": [
        "Hardware Engineer"
      ],
      "pub_date": 1797353176,
      "salary_period": "annual",
      "seniority": [
        "Senior"
      ],
      "timezone_restrictions": [],
      "title": "Senior Rust Developer (India - Remote)"
    }
  ],
  "limit": 20,
  "page": 1,
  "query": "rust",
  "sort": "relevant",
  "source_url": "https://himalayas.app/jobs/api/search?q=rust&page=1",
  "total_count": 617,
  "updated_at": 1798140693
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].title` | The title of the remote job opening. |
| `items[].company_name` | The name of the company hiring for the position. |
| `items[].application_link` | The URL directing candidates to the job posting or application page. |
| `items[].pub_date` | The job publication timestamp expressed as a Unix epoch in seconds. |
| `items[].expiry_date` | The expected expiration timestamp for the listing expressed as a Unix epoch in seconds. |
| `items[].location_restrictions` | An array of country names where applicants must be located to be eligible. |
| `items[].timezone_restrictions` | An array of allowed UTC timezone offsets represented as numbers. |
| `items[].seniority` | An array of seniority classifications assigned to the role, such as Senior or Mid-level. |
| `total_count` | The total number of job listings matching the query and filter parameters. |

### Notes

- Filters for employment_type (e.g., Full Time, Contractor) and seniority (e.g., Mid-level, Senior) accept comma-separated strings but reject unlisted variants like Internship or Junior.
- The country parameter accepts a single country name or ISO code, while region names like Europe are invalid; set worldwide to true for unrestricted roles.
- Pagination supports up to 20 items per request using the limit parameter and either 1-based page numbers or the opaque continuation token.
- To retrieve job listings without searching by keywords, use [himalayas/list-jobs](list-jobs.md).
- Data comes from Himalayas Remote Jobs and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/himalayas/search-jobs.json`](../../../catalog/models/himalayas/search-jobs.json) · Store page: https://www.sandbase.ai/model/himalayas/search-jobs
