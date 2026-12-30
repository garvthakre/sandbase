# Paycom career pages Job Map API: pricing, parameters and code examples

`paycomonline/job-map` · data API · Paycom career pages · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/paycom-career-pages.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=paycomonline%2Fjob-map#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To see where an employer is hiring or to list all open postings in one call without paging; use job for details.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=paycomonline%2Fjob-map#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=paycomonline%2Fjob-map#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "paycomonline/job-map", "clientkey": "870330F1FA6B5B9A3317D134FFAF1355"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('paycomonline/job-map', {'clientkey': '870330F1FA6B5B9A3317D134FFAF1355'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("paycomonline/job-map", {
  "clientkey": "870330F1FA6B5B9A3317D134FFAF1355"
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
	result, err := c.Run(ctx, "paycomonline/job-map", sandbase.Params{
		"clientkey": "870330F1FA6B5B9A3317D134FFAF1355",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/paycomonline/job-map` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted employer recruitment URL on paycomonline.net that carries the clientkey: .../v4/ats/web.php/jobs?clientkey=..., .../v4/ats/web.php/portal/{clientkey}/career-page or .../portal/{clientkey}/jobs/{job_id}.…  |
| `clientkey` | string |  | The employer's 32-hex Paycom job-board key, i.e. the {clientkey} in https://www.paycomonline.net/v4/ats/web.php/portal/{clientkey}/career-page or ?clientkey=. Exactly one of clientkey or url. Pattern: ^[0-9A-Fa-f]{32}$.  |

## Details

This API retrieves all open job postings on an employer's Paycom career board grouped by physical hiring location along with geographic coordinates. It requires either the employer's 32-character hexadecimal client key or a valid Paycom career page URL. The response includes complete location metadata and summaries for all current job openings without requiring pagination.

### Use cases

- Plot an employer's active job vacancies on an interactive geographic map.
- Retrieve an employer's entire inventory of open jobs in a single request without pagination.
- Track which locations have active hiring demand or priority openings.
- Extract job IDs to fetch detailed job specifications via secondary endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/paycomonline/job-map" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"clientkey": "870330F1FA6B5B9A3317D134FFAF1355"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `clientkey` | string | No | The employer's 32-hex Paycom job-board key, i.e. the {clientkey} in https://www.paycomonline.net/v4/ats/web.php/portal/{clientkey}/career-page or ?clientkey=. Exactly one of clientkey or url. Pattern: ^[0-9A-Fa-f]{32}$. |
| `url` | string | No | A pasted employer recruitment URL on paycomonline.net that carries the clientkey: .../v4/ats/web.php/jobs?clientkey=..., .../v4/ats/web.php/portal/{clientkey}/career-page or .../portal/{clientkey}/jobs/{job_id}. Exactly one of clientkey or url. Pattern: ^https?://(www\.)?paycomonline\.net/v4/ats/. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "career_page_url": "https://www.paycomonline.net/v4/ats/web.php/portal/870330F1FA6B5B9A3317D134FFAF1355/career-page",
  "clientkey": "870330F1FA6B5B9A3317D134FFAF1355",
  "job_count": 8,
  "locations": [
    {
      "id": "location-22890",
      "jobs": [
        {
          "is_hot_job": true,
          "job_id": 345653,
          "title": "Internal Legal Counsel",
          "url": "https://www.paycomonline.net/v4/ats/web.php/portal/870330F1FA6B5B9A3317D134FFAF1355/jobs/345653"
        }
      ],
      "label": "Manhattan, Queens, Bronx, Staten Island - New York, NY 10013",
      "latitude": 40.717287,
      "location_id": "locationId-22890",
      "longitude": -74.006968
    }
  ],
  "observed_at_ms": 1798442278718,
  "source": "paycomonline.net"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `job_count` | The total number of open job postings listed across all locations. |
| `locations[].id` | The internal DOM or CSS identifier for the location element on the career board. |
| `locations[].location_id` | The identifier assigned by Paycom to the specific office or site. |
| `locations[].label` | The human-readable name, address, or region describing the location. |
| `locations[].latitude` | The geographic latitude coordinate of the location in decimal degrees. |
| `locations[].longitude` | The geographic longitude coordinate of the location in decimal degrees. |
| `locations[].jobs[].job_id` | The unique numerical identifier for the specific job posting. |
| `locations[].jobs[].title` | The position title for the job listing. |
| `locations[].jobs[].is_hot_job` | A boolean indicating whether the posting is flagged as a featured or priority hire. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the data was retrieved. |

### Notes

- Requests must include exactly one of 'clientkey' (a 32-character hex string) or 'url' (a Paycom recruitment URL matching '^https?://(www\.)?paycomonline\.net/v4/ats/').
- All open postings across all locations are returned in a single response, eliminating the need to handle pagination.
- To retrieve full position details such as descriptions and salary data for a returned 'job_id', query [paycomonline/job](job.md).
- Data comes from Paycom career pages and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/paycomonline/job-map.json`](../../../catalog/models/paycomonline/job-map.json) · Store page: https://www.sandbase.ai/model/paycomonline/job-map
