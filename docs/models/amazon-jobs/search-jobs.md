# Amazon Jobs Role Search API: pricing, parameters and code examples

`amazon-jobs/search-jobs` · data API · Amazon Jobs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-jobs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-jobs%2Fsearch-jobs#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding open roles at Amazon or AWS by keyword, country, city, or job category.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-jobs%2Fsearch-jobs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-jobs%2Fsearch-jobs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-jobs/search-jobs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-jobs/search-jobs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-jobs/search-jobs", {});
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
	result, err := c.Run(ctx, "amazon-jobs/search-jobs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-jobs/search-jobs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | Filter by city name (e.g. Seattle, Redmond).  |
| `sort` | string |  | Sort order (default relevant).  |
| `limit` | number |  | Results per page (default 10, max 100).  |
| `query` | string |  | Search query string (e.g. software, machine learning).  |
| `offset` | number |  | Zero-based result offset (default 0).  |
| `country` | string |  | ISO 3-letter country code (e.g. USA, GBR, IND, DEU, CAN). Pattern: ^[A-Za-z]{2,3}$.  |
| `category` | string |  | Filter by job category slug (e.g. software-development).  |
| `continuation` | string |  | Opaque offset cursor returned by a previous page.  |
| `schedule_type` | string |  | Filter by schedule type.  |
| `business_category` | string |  | Filter by Amazon business category slug (e.g. aws, alexa).  |

## Details

This API returns a paginated list of open positions from Amazon Jobs, including job titles, locations, organizational categories, and application URLs. All request parameters are optional, allowing searches to be filtered by text query, country, city, business category, job category, or schedule type.

### Use cases

- Monitoring software development vacancies across specific Amazon hub cities.
- Tracking hiring volume across specific business units like AWS or Alexa.
- Aggregating full-time Amazon job listings into a localized career portal.
- Filtering open roles by job category and ISO country code.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-jobs/search-jobs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `business_category` | string | No | Filter by Amazon business category slug (e.g. aws, alexa). |
| `category` | string | No | Filter by job category slug (e.g. software-development). |
| `city` | string | No | Filter by city name (e.g. Seattle, Redmond). |
| `continuation` | string | No | Opaque offset cursor returned by a previous page. |
| `country` | string | No | ISO 3-letter country code (e.g. USA, GBR, IND, DEU, CAN). Pattern: ^[A-Za-z]{2,3}$. |
| `limit` | number | No | Results per page (default 10, max 100). |
| `offset` | number | No | Zero-based result offset (default 0). |
| `query` | string | No | Search query string (e.g. software, machine learning). |
| `schedule_type` | string | No | Filter by schedule type. |
| `sort` | string | No | Sort order (default relevant). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "business_category": "kindlecontent",
      "city": "Dubai",
      "company_name": "Souq.com FZ LLC",
      "country_code": "ARE",
      "description_short": "Are you passionate about helping businesses grow and thrive? Amazon is looking for a motivated and customer-focused Account Representative to join our Sales ...",
      "id": "a9987713-0f3f-4199-816e-8184ebf3a28d",
      "id_icims": "10602081",
      "job_category": "Sales, Advertising, & Account Management",
      "job_family": "Sales/Account Management",
      "location": "AE, Dubai",
      "normalized_location": "Dubai, ARE",
      "posted_date": "November 11, 2026",
      "schedule_type": "full-time",
      "state": null,
      "team": null,
      "title": "Account Manager",
      "updated_time": "20 minutes",
      "url": "https://www.amazon.jobs/en/jobs/10602081/account-manager"
    }
  ],
  "limit": 10,
  "offset": 0,
  "query": null,
  "source_url": "https://www.amazon.jobs/en/search.json?offset=0&result_limit=10",
  "total": 10000
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].id` | Unique UUID assigned to the job listing. |
| `items[].id_icims` | Internal requisition identifier for the job post. |
| `items[].title` | Official job title of the position. |
| `items[].business_category` | Slug identifier for the Amazon business unit or division. |
| `items[].normalized_location` | Standardized location string formatted with city, province or state (when available), and 3-letter ISO country code. |
| `items[].posted_date` | Date the listing was posted, formatted as a human-readable date string. |
| `items[].url` | Direct link to the job posting page on amazon.jobs. |
| `total` | Total count of job openings matching the search criteria. |

### Notes

- Pagination is controlled using the 'limit' (default 10, max 100) and 'offset' parameters, or by passing the 'continuation' token returned from a previous page.
- The 'country' filter accepts 2- or 3-letter ISO country codes such as USA, GBR, or IND.
- Detailed descriptions and requirements for a specific listing can be retrieved using [amazon-jobs/get-job](get-job.md).
- Data comes from Amazon Jobs and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-jobs/search-jobs.json`](../../../catalog/models/amazon-jobs/search-jobs.json) · Store page: https://www.sandbase.ai/model/amazon-jobs/search-jobs
