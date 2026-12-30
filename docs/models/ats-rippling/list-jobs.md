# Rippling ATS job boards List Jobs API: pricing, parameters and code examples

`ats-rippling/list-jobs` · data API · Rippling ATS job boards · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/rippling-ats-job-boards.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ats-rippling%2Flist-jobs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here with an employer's board slug (the path segment of https://ats.rippling.com/<board_slug>/jobs) or a pasted board URL; pass items[].id to get_job.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ats-rippling%2Flist-jobs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ats-rippling%2Flist-jobs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ats-rippling/list-jobs", "board_slug": "rippling"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ats-rippling/list-jobs', {'board_slug': 'rippling'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ats-rippling/list-jobs", {
  "board_slug": "rippling"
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
	result, err := c.Run(ctx, "ats-rippling/list-jobs", sandbase.Params{
		"board_slug": "rippling",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ats-rippling/list-jobs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted board URL https://ats.rippling.com/<board_slug>/jobs (locale-prefixed, /embed/ and ats.us1.rippling.com forms accepted). Its searchQuery, departments, workplaceType, country, state, city, page and pageSize…  |
| `city` | string |  | City name exactly as in board_filters locations[].city (e.g. Sunnyvale).  |
| `page` | number |  | 0-based page index, as on the site. Default 0. Mutually exclusive with continuation.  |
| `query` | string |  | Keyword search (the board's searchQuery), matched by Rippling against the posting title.  |
| `state` | string |  | State or region name exactly as in board_filters locations[].state (e.g. California).  |
| `country` | string |  | ISO 3166-1 alpha-2 country code (e.g. US, IN), as in board_filters locations[].country_code. Pattern: ^[A-Za-z]{2}$.  |
| `page_size` | number |  | Postings per page, 1 to 1000 (the site's own maximum). Default 20.  |
| `board_slug` | string |  | The employer's Rippling board slug: the path segment of https://ats.rippling.com/<board_slug>/jobs (e.g. covalent, swimlane). Case-insensitive. Exactly one of board_slug or url. Pattern: ^[A-Za-z0-9][A-Za-z0-9_-]{0,99}$.  |
| `departments` | array |  | Department names to restrict to (exact names as returned by board_filters or items[].department; repeated departments= parameters upstream).  |
| `continuation` | string |  | The continuation returned by the previous page; resumes with the same filters and page_size. Pattern: ^[0-9]{1,6}$.  |
| `workplace_type` | string |  | Restrict to one workplace type.  |
| `group_by_location` | boolean |  | true (default): one item per posting with every location in locations[]; false: the posting is repeated once per location, as the board does when groupJobsByLocation is off.  |

## Details

This endpoint returns a paginated list of active job postings from an employer's Rippling ATS board, including position titles, departments, locations, and public application URLs. It requires either a company board slug or a complete Rippling board URL. You can optionally filter listings by keyword, workplace type, department, and geographic location.

### Use cases

- Collecting active job listings from an employer's Rippling careers board for an aggregator.
- Tracking open roles within a specific department such as Engineering or Bizops.
- Filtering open positions by workplace arrangement, such as remote or on-site roles.
- Collecting posting IDs to query detailed role specifications and descriptions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ats-rippling/list-jobs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"board_slug": "rippling"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `board_slug` | string | No | The employer's Rippling board slug: the path segment of https://ats.rippling.com/<board_slug>/jobs (e.g. covalent, swimlane). Case-insensitive. Exactly one of board_slug or url. Pattern: ^[A-Za-z0-9][A-Za-z0-9_-]{0,99}$. |
| `city` | string | No | City name exactly as in board_filters locations[].city (e.g. Sunnyvale). |
| `continuation` | string | No | The continuation returned by the previous page; resumes with the same filters and page_size. Pattern: ^[0-9]{1,6}$. |
| `country` | string | No | ISO 3166-1 alpha-2 country code (e.g. US, IN), as in board_filters locations[].country_code. Pattern: ^[A-Za-z]{2}$. |
| `departments` | array<string> | No | Department names to restrict to (exact names as returned by board_filters or items[].department; repeated departments= parameters upstream). |
| `group_by_location` | boolean | No | true (default): one item per posting with every location in locations[]; false: the posting is repeated once per location, as the board does when groupJobsByLocation is off. |
| `page` | number | No | 0-based page index, as on the site. Default 0. Mutually exclusive with continuation. |
| `page_size` | number | No | Postings per page, 1 to 1000 (the site's own maximum). Default 20. |
| `query` | string | No | Keyword search (the board's searchQuery), matched by Rippling against the posting title. |
| `state` | string | No | State or region name exactly as in board_filters locations[].state (e.g. California). |
| `url` | string | No | A pasted board URL https://ats.rippling.com/<board_slug>/jobs (locale-prefixed, /embed/ and ats.us1.rippling.com forms accepted). Its searchQuery, departments, workplaceType, country, state, city, page and pageSize query parameters are used as defaults; explicit properties override them. Pattern: ^https?://. |
| `workplace_type` | string | No | Restrict to one workplace type. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "board_slug": "rippling",
  "board_url": "https://ats.rippling.com/rippling/jobs",
  "city": null,
  "continuation": "1",
  "count": 20,
  "country": null,
  "departments": [],
  "group_by_location": true,
  "items": [
    {
      "apply_url": "https://ats.rippling.com/rippling/jobs/84d388b6-7656-434c-8862-0312eb6b97ac/apply",
      "department": "Bizops",
      "id": "84d388b6-7656-434c-8862-0312eb6b97ac",
      "language": "en-US",
      "locations": [
        {
          "city": "San Francisco",
          "country": "United States",
          "country_code": "US",
          "name": "San Francisco, CA",
          "state": "California",
          "state_code": "CA",
          "workplace_type": "ON_SITE"
        }
      ],
      "title": "Business Operations Manager",
      "url": "https://ats.rippling.com/rippling/jobs/84d388b6-7656-434c-8862-0312eb6b97ac"
    }
  ],
  "observed_at_ms": 1798442062825,
  "page": 0,
  "page_size": 20,
  "query": null,
  "source": "ats.rippling.com",
  "source_url": "https://ats.rippling.com/api/v2/board/rippling/jobs?groupJobsByLocation=true&page=0&pageSize=20",
  "state": null,
  "total_items": 431,
  "total_pages": 22,
  "workplace_type": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].id` | The unique identifier string for the posting, passed to get detailed job information. |
| `items[].title` | The official title of the open job listing. |
| `items[].department` | The organizational department or team assigned to the job position. |
| `items[].locations[].name` | The human-readable city and state or region combination for the job location. |
| `items[].locations[].workplace_type` | The working environment setting for the position, such as ON_SITE or REMOTE. |
| `items[].apply_url` | The direct public web address where applicants can submit their application. |
| `total_items` | The total number of open job postings matching the query and filter criteria across all pages. |
| `continuation` | A pagination token string to pass into subsequent requests to fetch the next page of results. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the board data was captured. |

### Notes

- Requests require exactly one of board_slug or url to specify the target career site.
- Pagination is 0-based via page or can be iterated using continuation; page_size accepts values up to 1000.
- Valid filter values for department, workplace type, and location can be retrieved with [ats-rippling/board-filters](board-filters.md).
- Pass an entry's items[].id to ats-rippling/get-job to retrieve the complete job description.
- Data comes from Rippling ATS job boards and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ats-rippling/list-jobs.json`](../../../catalog/models/ats-rippling/list-jobs.json) · Store page: https://www.sandbase.ai/model/ats-rippling/list-jobs
