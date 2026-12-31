# SmartRecruiters Company Job Postings API: pricing, parameters and code examples

`smartrecruiters/list-company-jobs` · data API · SmartRecruiters · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/smartrecruiters.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=smartrecruiters%2Flist-company-jobs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List job postings for an employer using a company name or career URL. Filter listings by location or department keywords to gather current job IDs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=smartrecruiters%2Flist-company-jobs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=smartrecruiters%2Flist-company-jobs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "smartrecruiters/list-company-jobs", "company": "BoschGroup"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('smartrecruiters/list-company-jobs', {'company': 'BoschGroup'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("smartrecruiters/list-company-jobs", {
  "company": "BoschGroup"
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
	result, err := c.Run(ctx, "smartrecruiters/list-company-jobs", sandbase.Params{
		"company": "BoschGroup",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/smartrecruiters/list-company-jobs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted company URL: careers.smartrecruiters.com/<company>[/<brand page>], jobs.smartrecruiters.com/<company>, or api.smartrecruiters.com/v1/companies/<company>/postings (parsed only; the API host is never contacted).…  |
| `query` | string |  | Keywords, as typed into the career site's search box.  |
| `cursor` | string |  | next_cursor from the previous call; omit to start. Pattern: ^[0-9]{1,5}(\.[0-9]{1,5}\.[0-9]{1,5})?$.  |
| `company` | string |  | SmartRecruiters company identifier: the first path segment of jobs.smartrecruiters.com/<company> (e.g. ServiceNow, BoschGroup). find_companies resolves a name to it. Matched case-insensitively upstream. Pattern:…  |
| `location` | string |  | Case-insensitive text matched against each posting's location (city, region, country, or the career-site group heading), e.g. Bangalore.  |

## Details

This endpoint lists job postings published by a specific company on SmartRecruiters, with optional filters for keywords and locations. It requires either a company identifier or a direct SmartRecruiters company URL to retrieve the listings. Results are returned immediately for small catalogs or traversed through career site groups using cursor pagination for larger employers.

### Use cases

- Enumerate all current job openings for an employer starting from a pasted career page URL.
- Track new postings and open role volumes for a specific company over time.
- Filter a target employer's job listings by specific locations or department keywords.
- Collect job IDs from a company to retrieve detailed descriptions and compensation data using the job detail API.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/smartrecruiters/list-company-jobs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"company": "BoschGroup"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `company` | string | No | SmartRecruiters company identifier: the first path segment of jobs.smartrecruiters.com/<company> (e.g. ServiceNow, BoschGroup). find_companies resolves a name to it. Matched case-insensitively upstream. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{0,99}$. |
| `cursor` | string | No | next_cursor from the previous call; omit to start. Pattern: ^[0-9]{1,5}(\.[0-9]{1,5}\.[0-9]{1,5})?$. |
| `location` | string | No | Case-insensitive text matched against each posting's location (city, region, country, or the career-site group heading), e.g. Bangalore. |
| `query` | string | No | Keywords, as typed into the career site's search box. |
| `url` | string | No | A pasted company URL: careers.smartrecruiters.com/<company>[/<brand page>], jobs.smartrecruiters.com/<company>, or api.smartrecruiters.com/v1/companies/<company>/postings (parsed only; the API host is never contacted). Exactly one of company or url. Pattern: ^https?://((jobs/careers/www/api)\.)?smartrecruiters\.com/[A-Za-z0-9]. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "careers_url": "https://jobs.smartrecruiters.com/BoschGroup",
  "company": "BoschGroup",
  "count": 79,
  "cursor": null,
  "items": [
    {
      "employment_type": "Full-time",
      "group": "-, Slovakia (Slovak Republic)",
      "group_size": 1,
      "id": "744000162752203",
      "location": {
        "city": null,
        "country": null,
        "hybrid": null,
        "label": "-, Slovakia (Slovak Republic)",
        "region": null,
        "remote": null
      },
      "reference": "REF301121K",
      "released_at": null,
      "tags": [
        "Full-time"
      ],
      "title": "Servisný technik / Servisná technička - priemyselné kotly BOSCH",
      "url": "https://jobs.smartrecruiters.com/BoschGroup/744000162752203-servisny-technik-servisna-technicka-priemyselne-kotly-bosch"
    }
  ],
  "listing": "career_site",
  "location": null,
  "next_cursor": "2",
  "observed_at_ms": 1797262421607,
  "query": null,
  "source": "smartrecruiters.com",
  "total_found": 4643
}
```

### Response fields

| Field | Meaning |
|---|---|
| `company` | The unique SmartRecruiters identifier for the queried company. |
| `total_found` | The total number of job postings matching the query across the company's entire catalog. |
| `count` | The number of job posting objects returned in the current response items array. |
| `next_cursor` | Pagination token to pass as cursor in the subsequent request, or null when the end of the listing is reached. |
| `items[].id` | Unique numeric string identifier for the individual job posting. |
| `items[].title` | The advertised job title for the position. |
| `items[].location.label` | Display text describing the posting's geographic location or group header. |
| `items[].reference` | Internal reference code assigned to the job requisition, such as a requisition number. |
| `items[].url` | The direct URL to the public SmartRecruiters job application page. |
| `items[].employment_type` | The type of employment offered, such as Full-time or Internship. |

### Notes

- Provide exactly one of `company` (e.g., `BoschGroup`, resolvable via [smartrecruiters/find-companies](find-companies.md)) or a supported `url` string.
- When `next_cursor` contains a value, pass it into the `cursor` parameter of the next request to continue iterating through company groups until it returns `null`.
- To retrieve full job descriptions, qualification lists, and compensation details for individual results, use [smartrecruiters/get-job](get-job.md) with `items[].id`.
- Data comes from SmartRecruiters and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/smartrecruiters/list-company-jobs.json`](../../../catalog/models/smartrecruiters/list-company-jobs.json) · Store page: https://www.sandbase.ai/model/smartrecruiters/list-company-jobs
