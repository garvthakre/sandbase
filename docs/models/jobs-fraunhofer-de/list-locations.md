# Fraunhofer jobs Hiring Locations API: pricing, parameters and code examples

`jobs-fraunhofer-de/list-locations` · data API · Fraunhofer jobs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fraunhofer-jobs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=jobs-fraunhofer-de%2Flist-locations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To see where Fraunhofer is hiring, or to get cluster coordinates for list_jobs_by_location.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=jobs-fraunhofer-de%2Flist-locations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=jobs-fraunhofer-de%2Flist-locations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "jobs-fraunhofer-de/list-locations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('jobs-fraunhofer-de/list-locations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("jobs-fraunhofer-de/list-locations", {});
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
	result, err := c.Run(ctx, "jobs-fraunhofer-de/list-locations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/jobs-fraunhofer-de/list-locations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Optional full-text filter on postings (the service's jobTitle), matched across both posting languages.  |

## Details

This API returns geographic clusters of active job postings across Fraunhofer research institutes, providing coordinates and job counts per location. It accepts an optional title query parameter to filter clusters by specific role keywords across both German and English listings.

### Use cases

- Plot hiring heatmaps and open position counts on an interactive map.
- Obtain coordinate pairs to query specific position listings using [jobs-fraunhofer-de/list-jobs-by-location](list-jobs-by-location.md).
- Identify which Fraunhofer institutes currently have vacancies for specific job titles.
- Monitor regional distribution and shifts in open research positions over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/jobs-fraunhofer-de/list-locations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Optional full-text filter on postings (the service's jobTitle), matched across both posting languages. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 102,
  "locations": [
    {
      "latitude": "48.7483",
      "longitude": "9.0899",
      "total": 62
    }
  ],
  "observed_at_ms": 1798473112165,
  "query": "",
  "total_jobs": 830
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of distinct location clusters returned. |
| `locations[]` | A list of geographic location clusters where active postings are located. |
| `locations[].latitude` | The cluster latitude expressed as a decimal coordinate string. |
| `locations[].longitude` | The cluster longitude expressed as a decimal coordinate string. |
| `locations[].total` | The number of active job postings at this location cluster. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the cluster data was recorded. |
| `query` | The active search keyword used to filter the clusters, or an empty string if unfiltered. |
| `total_jobs` | The aggregate number of job postings across all returned location clusters. |

### Notes

- Sending an empty JSON body `{}` returns all available hiring clusters without filtering.
- The `latitude` and `longitude` values are exact strings designed to be passed directly into [jobs-fraunhofer-de/list-jobs-by-location](list-jobs-by-location.md).
- The `query` parameter matches keywords against job titles across both German and English postings.
- Data comes from Fraunhofer jobs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/jobs-fraunhofer-de/list-locations.json`](../../../catalog/models/jobs-fraunhofer-de/list-locations.json) · Store page: https://www.sandbase.ai/model/jobs-fraunhofer-de/list-locations
