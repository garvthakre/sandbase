# Fraunhofer jobs Keyword Search API: pricing, parameters and code examples

`jobs-fraunhofer-de/search-jobs` · data API · Fraunhofer jobs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fraunhofer-jobs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=jobs-fraunhofer-de%2Fsearch-jobs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here for a keyword or filtered search; pass a row's job_id or url to get_job.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=jobs-fraunhofer-de%2Fsearch-jobs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=jobs-fraunhofer-de%2Fsearch-jobs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "jobs-fraunhofer-de/search-jobs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('jobs-fraunhofer-de/search-jobs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("jobs-fraunhofer-de/search-jobs", {});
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
	result, err := c.Run(ctx, "jobs-fraunhofer-de/search-jobs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/jobs-fraunhofer-de/search-jobs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `area` | string |  | Area of activity facet (customfield2). Values from list_facets.  |
| `sort` | string |  | Ordering: newest (referencedate desc), or by title, work location or institute.  |
| `query` | string |  | Keyword query (the site's `q`). Empty or absent lists every posting.  |
| `state` | string |  | German state facet (customfield5), e.g. Bayern. Values from list_facets.  |
| `locale` | string |  | UI locale of the page. Rows mix both posting languages regardless of locale; facet labels are locale-specific.  |
| `language` | string |  | Posting language facet (lang).  |
| `location` | string |  | Place text (the site's `locationsearch`), e.g. Stuttgart. ANDed with the keyword.  |
| `startrow` | number |  | Offset of the first row (0, 25, 50, ...). The continuation cursor of the previous page is the next startrow.  |
| `institute` | string |  | Institute facet (customfield4), e.g. "SIT - Secure Information Technology". Values from list_facets.  |
| `entry_level` | string |  | Entry level facet (customfield1), e.g. Direkteinstieg. Values from list_facets.  |
| `phd_intention` | string |  | PhD intention facet (customfield3), Ja/Nein in de_DE. Values from list_facets.  |

## Details

This API searches job postings across Fraunhofer institutes by keyword, location, and multiple facet filters. It returns paginated lists of matching job summaries containing titles, locations, institutes, and identifiers. All parameters are optional, allowing broad discovery or targeted filtering.

### Use cases

- Search for job openings by keyword and city to find relevant roles in a specific region.
- Filter active listings by specific institutes or areas of activity using facet criteria.
- Track newly published opportunities at Fraunhofer institutes sorted by most recent first.
- Retrieve job IDs to fetch detailed posting descriptions using the individual job endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/jobs-fraunhofer-de/search-jobs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `area` | string | No | Area of activity facet (customfield2). Values from list_facets. |
| `entry_level` | string | No | Entry level facet (customfield1), e.g. Direkteinstieg. Values from list_facets. |
| `institute` | string | No | Institute facet (customfield4), e.g. "SIT - Secure Information Technology". Values from list_facets. |
| `language` | string | No | Posting language facet (lang). |
| `locale` | string | No | UI locale of the page. Rows mix both posting languages regardless of locale; facet labels are locale-specific. |
| `location` | string | No | Place text (the site's `locationsearch`), e.g. Stuttgart. ANDed with the keyword. |
| `phd_intention` | string | No | PhD intention facet (customfield3), Ja/Nein in de_DE. Values from list_facets. |
| `query` | string | No | Keyword query (the site's `q`). Empty or absent lists every posting. |
| `sort` | string | No | Ordering: newest (referencedate desc), or by title, work location or institute. |
| `startrow` | number | No | Offset of the first row (0, 25, 50, ...). The continuation cursor of the previous page is the next startrow. |
| `state` | string | No | German state facet (customfield5), e.g. Bayern. Values from list_facets. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "jobs": [
    {
      "institute": "IPT - Produktionstechnologie",
      "job_id": "1443637233",
      "location": "Aachen",
      "title": "Wissenschaftliche*r Mitarbeiter*in Projektmanager*in - Produktionsqualität und Digitalisierung",
      "url": "https://jobs.fraunhofer.de/job/Aachen-Wissenschaftlicher-Mitarbeiterin-Projektmanagerin-Produktionsqualit%C3%A4t-und-Digitalisierung-52074/1443637233/"
    }
  ],
  "locale": "de_DE",
  "location": "",
  "observed_at_ms": 1798473114188,
  "page": 1,
  "pages": 30,
  "query": "",
  "source_url": "https://jobs.fraunhofer.de/search/?q=&locationsearch=&startrow=0&sortColumn=referencedate&sortDirection=desc&locale=de_DE&createNewAlert=false",
  "startrow": 0,
  "total": 744
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of job listings returned in the current page. |
| `jobs` | Array of job summary objects matching the search criteria. |
| `jobs[].institute` | Name and code of the Fraunhofer institute offering the position. |
| `jobs[].job_id` | Unique string identifier for the job posting. |
| `jobs[].location` | City or primary work location for the job. |
| `jobs[].title` | Job title or role description. |
| `jobs[].url` | Full web URL to the official job posting page. |
| `page` | Current 1-based page number of the result set. |
| `pages` | Total number of available pages for the search query. |
| `total` | Total number of job postings matching the search query across all pages. |

### Notes

- Pagination advances using the `startrow` offset parameter in steps of 25 (e.g., 0, 25, 50).
- Filter strings for parameters like `institute`, `area`, `entry_level`, and `state` must match exact values returned by [jobs-fraunhofer-de/list-facets](list-facets.md).
- Results do not include publication dates; retrieve full dates and details by passing `job_id` to [jobs-fraunhofer-de/get-job](get-job.md).
- The `query` and `location` parameters are combined using logical AND, and queries with zero matches return an empty list with a total of 0.
- Data comes from Fraunhofer jobs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/jobs-fraunhofer-de/search-jobs.json`](../../../catalog/models/jobs-fraunhofer-de/search-jobs.json) · Store page: https://www.sandbase.ai/model/jobs-fraunhofer-de/search-jobs
