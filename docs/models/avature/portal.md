# Avature career portals Portal API: pricing, parameters and code examples

`avature/portal` · data API · Avature career portals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/avature-career-portals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=avature%2Fportal#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to confirm a tenant subdomain and portal path exist on Avature, inspect total open roles and available search facets, and preview top listings before paginating with jobs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=avature%2Fportal#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=avature%2Fportal#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "avature/portal", "tenant": "uclahealth"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('avature/portal', {'tenant': 'uclahealth'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("avature/portal", {
  "tenant": "uclahealth"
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
	result, err := c.Run(ctx, "avature/portal", sandbase.Params{
		"tenant": "uclahealth",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/avature/portal` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted Avature portal URL such as https://uclahealth.avature.net/careers/SearchJobs. Exactly one of tenant or url. Pattern: ^https?://.  |
| `tenant` | string |  | The employer's Avature subdomain label (the <tenant> in https://<tenant>.avature.net/careers/SearchJobs, e.g. uclahealth, bloomberg, maximus). Pattern: `^[A-Za-z0-9](?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?$`.  |
| `portal_path` | string |  | Portal URL path segment under the tenant host (defaults to careers). Omit when passing url. Pattern: ^[A-Za-z0-9][A-Za-z0-9_-]{0,63}$.  |

## Details

This API retrieves metadata, search facets, and top listing previews for an employer's Avature career portal. It accepts either an explicit portal URL or an Avature tenant subdomain combined with an optional portal path.

### Use cases

- Verify that an employer's Avature tenant subdomain and portal path are active before querying listings.
- Inspect the total number of open roles across a company's career site.
- Discover available filter categories, field IDs, and options to construct structured search requests.
- Preview the latest top job postings and grab direct links to individual role detail pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/avature/portal" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"tenant": "uclahealth"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `portal_path` | string | No | Portal URL path segment under the tenant host (defaults to careers). Omit when passing url. Pattern: ^[A-Za-z0-9][A-Za-z0-9_-]{0,63}$. |
| `tenant` | string | No | The employer's Avature subdomain label (the <tenant> in https://<tenant>.avature.net/careers/SearchJobs, e.g. uclahealth, bloomberg, maximus). Pattern: `^[A-Za-z0-9](?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?$`. |
| `url` | string | No | A pasted Avature portal URL such as https://uclahealth.avature.net/careers/SearchJobs. Exactly one of tenant or url. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "description": "Find Jobs External Careers",
  "facets": [
    {
      "field_name": "1178",
      "name": "City",
      "options": [
        "Agoura Hills"
      ]
    }
  ],
  "language": "en_US",
  "observed_at_ms": 1798476596245,
  "portal_id": "26",
  "portal_name": "External Careers",
  "portal_path": "careers",
  "portal_url": "https://uclahealth.avature.net/careers/SearchJobs",
  "sample_jobs": [
    {
      "category": "Clerical/Administrative",
      "id": "34681",
      "location": "Torrance, CA, USA",
      "posted_date": "12/23/2026",
      "reference": "Ref #34595",
      "snippet": null,
      "title": "Front Office Admin Support- Torrance Skypark Primary & Specialty",
      "url": "https://uclahealth.avature.net/careers/JobDetail/Front-Office-Admin-Support-Torrance-Skypark-Primary-Specialty/34681"
    }
  ],
  "source": "avature.net",
  "source_url": "https://uclahealth.avature.net/careers/SearchJobs?jobOffset=0&jobRecordsPerPage=12",
  "tenant": "uclahealth",
  "title": "Job Search | UCLA Health",
  "total_jobs": 697
}
```

### Response fields

| Field | Meaning |
|---|---|
| `tenant` | The employer's Avature subdomain identifier. |
| `portal_id` | The internal numeric identifier assigned to the specific career portal instance as a string. |
| `total_jobs` | The total integer count of open job listings currently indexed on the portal. |
| `facets[].name` | The human-readable label for a search filter category, such as City or Employment Type. |
| `facets[].field_name` | The internal field identifier used to apply this facet in search queries. |
| `facets[].options[]` | Available filter option values for a specific facet category. |
| `sample_jobs[].id` | The unique numeric ID string identifying the individual job listing. |
| `sample_jobs[].posted_date` | The date the role was published, formatted as MM/DD/YYYY. |
| `sample_jobs[].url` | The direct web address to the job's detail page on the employer's portal. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the portal data was fetched. |

### Notes

- You must supply either `url` or `tenant`, but not both.
- The `portal_path` defaults to `careers` when omitting `url` and providing only `tenant`.
- Use discovered filter fields and portal paths to paginate through full vacancy lists using [avature/jobs](jobs.md).
- Direct links from `sample_jobs[].url` or specific role IDs can be used to pull individual listing details via [avature/job](job.md).
- Data comes from Avature career portals and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/avature/portal.json`](../../../catalog/models/avature/portal.json) · Store page: https://www.sandbase.ai/model/avature/portal
