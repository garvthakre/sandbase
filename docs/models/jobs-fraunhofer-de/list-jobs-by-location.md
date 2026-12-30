# Fraunhofer jobs List Jobs by Location API: pricing, parameters and code examples

`jobs-fraunhofer-de/list-jobs-by-location` · data API · Fraunhofer jobs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fraunhofer-jobs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=jobs-fraunhofer-de%2Flist-jobs-by-location#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For every posting at a place with its date and institute; pass job_id to get_job for the full text.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=jobs-fraunhofer-de%2Flist-jobs-by-location#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=jobs-fraunhofer-de%2Flist-jobs-by-location#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "jobs-fraunhofer-de/list-jobs-by-location", "latitude": "48.7483", "longitude": "9.0899"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('jobs-fraunhofer-de/list-jobs-by-location', {'latitude': '48.7483', 'longitude': '9.0899'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("jobs-fraunhofer-de/list-jobs-by-location", {
  "latitude": "48.7483",
  "longitude": "9.0899"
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
	result, err := c.Run(ctx, "jobs-fraunhofer-de/list-jobs-by-location", sandbase.Params{
		"latitude": "48.7483",
		"longitude": "9.0899",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/jobs-fraunhofer-de/list-jobs-by-location` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Optional full-text filter (the service's jobTitle).  |
| `latitude` | string | yes | Cluster latitude exactly as list_locations returns it, e.g. 48.7483. Pattern: ^-?[0-9]{1,3}\.[0-9]{1,6}$.  |
| `longitude` | string | yes | Cluster longitude exactly as list_locations returns it, e.g. 9.0899. Pattern: ^-?[0-9]{1,3}\.[0-9]{1,6}$.  |

## Details

This endpoint returns all job postings associated with a specific geographic cluster, including publication dates, institutes, and direct listing URLs. It requires precise latitude and longitude coordinates matching a known cluster and accepts an optional keyword query to filter job titles. Results are returned in a single array without pagination.

### Use cases

- Retrieve all active job postings for a specific Fraunhofer institute or campus location.
- Monitor newly published listings at a target cluster using posting dates.
- Filter location-specific jobs by keyword to find relevant research or internship roles.
- Collect job IDs for a city or facility to fetch full descriptions via the job detail endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/jobs-fraunhofer-de/list-jobs-by-location" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"latitude": "48.7483", "longitude": "9.0899"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `latitude` | string | Yes | Cluster latitude exactly as list_locations returns it, e.g. 48.7483. Pattern: ^-?[0-9]{1,3}\.[0-9]{1,6}$. |
| `longitude` | string | Yes | Cluster longitude exactly as list_locations returns it, e.g. 9.0899. Pattern: ^-?[0-9]{1,3}\.[0-9]{1,6}$. |
| `query` | string | No | Optional full-text filter (the service's jobTitle). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "coordinates": "48.7483,9.0899",
  "count": 62,
  "jobs": [
    {
      "city": "Stuttgart",
      "country": "DE",
      "department": "Layout_Informell_Verwaltung (Du)",
      "external_visible": true,
      "institute": "IAO - Arbeitswirtschaft und Organisation",
      "job_id": "1082174901",
      "location": "Stuttgart, DE, 70569",
      "posted_on": "2026-12-10",
      "posted_on_text": "Dec 10, 2026, 2:00:00 AM",
      "slug": "Stuttgart-Bewirb-Dich-hier-als-Pflichtpraktikantin-70569",
      "state": null,
      "title": "Bewirb Dich hier als Pflichtpraktikant*in",
      "url": "https://jobs.fraunhofer.de/job/Stuttgart-Bewirb-Dich-hier-als-Pflichtpraktikantin-70569/1082174901/",
      "zip": "70569"
    }
  ],
  "observed_at_ms": 1798473112661,
  "query": ""
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of job postings returned for the specified location coordinates and filter. |
| `jobs[].job_id` | The unique numerical identifier for the job posting. |
| `jobs[].title` | The published job title. |
| `jobs[].institute` | The specific Fraunhofer institute or facility hosting the position. |
| `jobs[].department` | The organizational unit or template classification associated with the position. |
| `jobs[].posted_on` | The listing publication date formatted as an ISO 8601 string (YYYY-MM-DD). |
| `jobs[].posted_on_text` | The original date and time string of the posting as reported by the source. |
| `jobs[].url` | The canonical URL to the job posting on the Fraunhofer job portal. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the response data was captured. |

### Notes

- Coordinates must exactly match cluster values retrieved from [jobs-fraunhofer-de/list-locations](list-locations.md).
- Results are unpaginated; all matching listings for the selected cluster are returned in a single array.
- If coordinates do not correspond to an existing cluster, the endpoint returns a not found error unless a `query` parameter is present, which produces an empty array.
- Pass `jobs[].job_id` to [jobs-fraunhofer-de/get-job](get-job.md) to retrieve the full job description text.
- Data comes from Fraunhofer jobs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/jobs-fraunhofer-de/list-jobs-by-location.json`](../../../catalog/models/jobs-fraunhofer-de/list-jobs-by-location.json) · Store page: https://www.sandbase.ai/model/jobs-fraunhofer-de/list-jobs-by-location
