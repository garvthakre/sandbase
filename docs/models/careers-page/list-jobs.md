# Manatal Careers Page Job Openings API: pricing, parameters and code examples

`careers-page/list-jobs` · data API · Manatal Careers Page · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/manatal-careers-page.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=careers-page%2Flist-jobs#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Listing or searching open roles on a company's careers-page.com board with pagination.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=careers-page%2Flist-jobs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=careers-page%2Flist-jobs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "careers-page/list-jobs", "slug": "manatal"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('careers-page/list-jobs', {'slug': 'manatal'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("careers-page/list-jobs", {
  "slug": "manatal"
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
	result, err := c.Run(ctx, "careers-page/list-jobs", sandbase.Params{
		"slug": "manatal",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/careers-page/list-jobs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full careers-page.com URL.  |
| `page` | number |  | 1-based page number (default 1).  |
| `slug` | string |  | Company career-page slug (e.g. 'manatal').  |
| `limit` | number |  | Results per page (default 20).  |
| `query` | string |  | Optional search keyword.  |

## Details

This API retrieves a paginated list of active job postings from a company's Manatal-hosted careers board on careers-page.com. It requires either the company slug or the full career page URL, with optional parameters for pagination and keyword searching.

### Use cases

- Scraping current job openings from a company hosted on Manatal.
- Searching for specific job titles or departments within an employer's job board.
- Building an automated feed that monitors new job vacancies at target companies.
- Extracting direct job application links and unique job hashes to fetch full role descriptions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/careers-page/list-jobs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "manatal"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Results per page (default 20). |
| `page` | number | No | 1-based page number (default 1). |
| `query` | string | No | Optional search keyword. |
| `slug` | string | No | Company career-page slug (e.g. 'manatal'). |
| `url` | string | No | Full careers-page.com URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "company_slug": "manatal",
  "has_next": true,
  "items": [
    {
      "address": "Chidlom, Bangkok",
      "city": "Bangkok",
      "contract_details": "full_time",
      "country": "Thailand",
      "description_text": "AI Content Marketing Internship Manatal is an HRTech software service (B2B SaaS) company headquartered in Bangkok, Thailand. Manatal is one of the fastest-gr...",
      "hash": "L9Y69V66",
      "id": 2883259,
      "is_pinned": false,
      "is_remote": null,
      "is_salary_visible": false,
      "location_display": "Bangkok, Bangkok, Thailand",
      "organization_name": "Marketing",
      "position_name": "AI Content Marketing Internship",
      "state": "Bangkok",
      "url": "https://www.careers-page.com/manatal/job/L9Y69V66",
      "zipcode": null
    }
  ],
  "page": 1,
  "returned": 20,
  "total_results": 32,
  "url": "https://www.careers-page.com/manatal"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `company_slug` | The unique identifier slug for the company on careers-page.com. |
| `has_next` | Boolean indicating whether there are additional pages of results available. |
| `items[].id` | The unique integer identifier for the job posting. |
| `items[].hash` | The short alphanumeric identifier for the job, used in the posting's URL. |
| `items[].position_name` | The job title for the opening. |
| `items[].organization_name` | The department or business unit listing the position, such as Marketing or Customer Success. |
| `items[].contract_details` | The employment arrangement type, such as 'full_time'. |
| `items[].location_display` | A human-readable string of the job's location, including city, state, and country. |
| `items[].url` | The full direct web URL to the job posting on careers-page.com. |
| `total_results` | The total count of job openings matching the request across all pages. |

### Notes

- Target the board using either the `slug` parameter (e.g., 'manatal') or the full `url` parameter.
- Pagination is controlled using 1-based `page` indexing alongside `limit`, which defaults to 20 items per page.
- To retrieve full details for an individual role found in `items[]`, use the job's hash or URL with the [careers-page/get-job](get-job.md) API.
- Data comes from Manatal Careers Page and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/careers-page/list-jobs.json`](../../../catalog/models/careers-page/list-jobs.json) · Store page: https://www.sandbase.ai/model/careers-page/list-jobs
