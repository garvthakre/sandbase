# Lever job boards Postings API: pricing, parameters and code examples

`lever/postings` · data API · Lever job boards · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lever-job-boards.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lever%2Fpostings#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Enumerate or filter a company's openings when you know its Lever board slug (the <company> in https://jobs.lever.co/<company>).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lever%2Fpostings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lever%2Fpostings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lever/postings", "company": "leverdemo-8"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lever/postings', {'company': 'leverdemo-8'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lever/postings", {
  "company": "leverdemo-8"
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
	result, err := c.Run(ctx, "lever/postings", sandbase.Params{
		"company": "leverdemo-8",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lever/postings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `skip` | number |  | Offset into the filtered list; pass `next_skip` from the previous page to continue.  |
| `team` | string |  | Exact team category string (server-side filter, case-insensitive on Lever's side, e.g. Platform).  |
| `level` | string |  | Exact level category string (server-side filter; many boards post no level and then return no postings).  |
| `limit` | number |  | Page size.  |
| `region` | string |  | Lever data center hosting the board: `us` (jobs.lever.co, api.lever.co) or `eu` (jobs.eu.lever.co, api.eu.lever.co). A board exists in exactly one region; the other answers not_found.  |
| `company` | string | yes | Board slug: the <company> segment of https://jobs.lever.co/<company>, as published (e.g. spotify, palantir, leverdemo-8). Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{0,99}$.  |
| `location` | string |  | Exact location string (server-side filter, case-sensitive; matches any of the posting's locations, e.g. Stockholm).  |
| `commitment` | string |  | Exact commitment category string (server-side filter, e.g. Permanent, Full-time).  |
| `department` | string |  | Exact department category string (server-side filter, e.g. Engineering).  |
| `include_body` | boolean |  | Include the full description (`body`) on every item. Each body is roughly 5-15 KB.  |

## Details

This API returns active job postings for a specified Lever-hosted career board. It requires the company board slug and accepts optional server-side filters such as department, team, location, commitment, and level. Results support offset-based pagination and can optionally include the full HTML job description.

### Use cases

- Sync open vacancies from an organization's Lever board directly into an internal job portal.
- Monitor specific career openings filtered by team or location, such as remote Engineering positions.
- Aggregate structured job data, application URLs, and salary listings across multiple employers.
- Collect posting IDs to schedule deeper, individual job detail queries using the single posting endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lever/postings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"company": "leverdemo-8"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `commitment` | string | No | Exact commitment category string (server-side filter, e.g. Permanent, Full-time). |
| `company` | string | Yes | Board slug: the <company> segment of https://jobs.lever.co/<company>, as published (e.g. spotify, palantir, leverdemo-8). Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{0,99}$. |
| `department` | string | No | Exact department category string (server-side filter, e.g. Engineering). |
| `include_body` | boolean | No | Include the full description (`body`) on every item. Each body is roughly 5-15 KB. |
| `level` | string | No | Exact level category string (server-side filter; many boards post no level and then return no postings). |
| `limit` | number | No | Page size. |
| `location` | string | No | Exact location string (server-side filter, case-sensitive; matches any of the posting's locations, e.g. Stockholm). |
| `region` | string | No | Lever data center hosting the board: `us` (jobs.lever.co, api.lever.co) or `eu` (jobs.eu.lever.co, api.eu.lever.co). A board exists in exactly one region; the other answers not_found. |
| `skip` | number | No | Offset into the filtered list; pass `next_skip` from the previous page to continue. |
| `team` | string | No | Exact team category string (server-side filter, case-insensitive on Lever's side, e.g. Platform). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://api.lever.co/v0/postings/leverdemo-8?mode=json&skip=0&limit=26",
  "board_url": "https://jobs.lever.co/leverdemo-8",
  "company": "leverdemo-8",
  "count": 25,
  "filters": {
    "commitment": null,
    "department": null,
    "level": null,
    "location": null,
    "team": null
  },
  "has_more": true,
  "limit": 25,
  "next_skip": 25,
  "observed_at_ms": 1798436632180,
  "postings": [
    {
      "all_locations": [
        "San Diego, California"
      ],
      "apply_url": "https://jobs.lever.co/leverdemo-8/767f50b5-03bc-488b-8f63-18bf07ccf70a/apply",
      "commitment": "Part-time",
      "company": "leverdemo-8",
      "country": "US",
      "created_at": "2020-02-19T23:22:06Z",
      "created_at_ms": 1582154526638,
      "department": "Customer Success",
      "hosted_url": "https://jobs.lever.co/leverdemo-8/767f50b5-03bc-488b-8f63-18bf07ccf70a",
      "id": "767f50b5-03bc-488b-8f63-18bf07ccf70a",
      "level": null,
      "location": "San Diego, California",
      "salary": null,
      "salary_description": null,
      "source_url": "https://jobs.lever.co/leverdemo-8/767f50b5-03bc-488b-8f63-18bf07ccf70a",
      "team": "Customer Success Team",
      "title": "[TEMPLATE] Customer Experience Specialist",
      "workplace_type": "remote"
    }
  ],
  "region": "us",
  "skip": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `company` | The company slug identifying the Lever job board. |
| `has_more` | Boolean flag indicating whether more job postings are available beyond the current page. |
| `next_skip` | The offset value to provide in the `skip` parameter of the next request to fetch the subsequent page. |
| `postings[].id` | The unique identifier (UUID string) assigned to the job posting. |
| `postings[].title` | The job title displayed on the posting. |
| `postings[].all_locations` | List of string location names where this job opening is valid. |
| `postings[].apply_url` | The direct public URL where candidates submit their application. |
| `postings[].workplace_type` | The work arrangement classification, such as 'remote', 'onsite', or 'unspecified'. |
| `postings[].created_at` | The timestamp when the job posting was created, in ISO 8601 UTC format. |

### Notes

- Filter strings for parameters like `department`, `location`, and `commitment` require exact matches; check available values with [lever/facets](facets.md).
- Pagination is handled via offset values using `limit` and `skip`, where `next_skip` supplies the offset for the following page.
- Boards are hosted in either the `us` or `eu` data region; specifying the wrong `region` parameter results in a not found response.
- To retrieve complete job descriptions directly within the list response, pass `include_body=true`, or inspect individual items via [lever/posting](posting.md).
- Data comes from Lever job boards and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lever/postings.json`](../../../catalog/models/lever/postings.json) · Store page: https://www.sandbase.ai/model/lever/postings
