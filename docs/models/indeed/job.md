# Indeed Job Posting Details API: pricing, parameters and code examples

`indeed/job` · data API · Indeed · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/indeed.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=indeed%2Fjob#inspect)

**Price:** variable (reference: $0.00085) · **Modes:** sync

Look up full details for a single Indeed job listing using its URL or 16-character job key.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.00085**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=indeed%2Fjob#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=indeed%2Fjob#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "indeed/job", "url": "https://www.indeed.com/viewjob?jk=add966fffa952736"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('indeed/job', {'url': 'https://www.indeed.com/viewjob?jk=add966fffa952736'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("indeed/job", {
  "url": "https://www.indeed.com/viewjob?jk=add966fffa952736"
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
	result, err := c.Run(ctx, "indeed/job", sandbase.Params{
		"url": "https://www.indeed.com/viewjob?jk=add966fffa952736",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/indeed/job` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Indeed job URL (e.g. https://www.indeed.com/viewjob?jk=bc4459db04a126de, or a search page URL carrying vjk=bc4459db04a126de) or the bare 16-character job key.  |

## Details

This endpoint returns comprehensive information for an individual Indeed job post, including the role title, employer name, full description, compensation range, and application link. It requires either a direct job view URL, a search URL containing the job parameter, or a standalone 16-character job identifier.

### Use cases

- Extract structured compensation and benefits data for labor market benchmarking.
- Ingest full job descriptions into candidate matching systems.
- Verify listing status and retrieve direct application links from saved job references.
- Track hiring patterns and work arrangements across specific employers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/indeed/job" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.indeed.com/viewjob?jk=add966fffa952736"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Indeed job URL (e.g. https://www.indeed.com/viewjob?jk=bc4459db04a126de, or a search page URL carrying vjk=bc4459db04a126de) or the bare 16-character job key. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "applyUrl": "http://www.indeed.com/job/barista-add966fffa952736",
    "benefits": [
      "paid sick time"
    ],
    "city": "Seattle",
    "company": "Biscuit & Bean",
    "companyUrl": "https://www.indeed.com/cmp/Biscuit-&-Bean",
    "country": "US",
    "createdUtc": 1796406931,
    "description": "Job Summary As a Barista, you’ll create welcoming café experiences by preparing and serving coffee, other non-alcoholic beverages, and food. You’ll deliver a...",
    "jobId": "add966fffa952736",
    "jobTypes": [
      "Part-time"
    ],
    "location": "Seattle, WA 98107",
    "postalCode": "98107",
    "remote": false,
    "salaryCurrency": "USD",
    "salaryMax": 65,
    "salaryMin": 22.5,
    "salaryUnit": "HOUR",
    "state": "WA",
    "title": "Barista",
    "url": "https://www.indeed.com/viewjob?jk=add966fffa952736"
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `found` | Indicates whether a matching job listing was located. |
| `data.jobId` | The unique 16-character identifier assigned to the job listing. |
| `data.title` | The job title of the position. |
| `data.company` | The name of the hiring employer. |
| `data.location` | The full geographic location string provided for the job. |
| `data.description` | The complete text of the job overview, responsibilities, and requirements. |
| `data.salaryMin` | The lower bound of the listed compensation rate. |
| `data.salaryUnit` | The time frequency applied to the salary figures, such as HOUR or YEAR. |
| `data.benefits[]` | An individual benefit or perk offered by the employer. |
| `data.applyUrl` | The external web link where candidates submit an application. |

### Notes

- Accepts full job view URLs with a jk parameter, search URLs with a vjk parameter, or the standalone 16-character job key.
- The found field evaluates to false when the provided key or URL does not match an existing listing.
- Compensation fields and benefits arrays remain empty if the employer omitted them from the original listing.

### Pricing

Billed at the data source's reported cost for the call, at most $0.00085 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/indeed/job.json`](../../../catalog/models/indeed/job.json) · Store page: https://www.sandbase.ai/model/indeed/job
