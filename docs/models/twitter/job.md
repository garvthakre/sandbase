# Twitter Job Listing Details API: pricing, parameters and code examples

`twitter/job` · data API · Twitter · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/twitter.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twitter%2Fjob#inspect)

**Price:** variable (reference: $0.0003) · **Modes:** sync

Get detailed information about a specific job post on Twitter (X) using its job URL or numeric identifier.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.0003**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Fjob#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Fjob#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twitter/job", "url": "https://x.com/i/jobs/1914529810732474369"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twitter/job', {'url': 'https://x.com/i/jobs/1914529810732474369'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twitter/job", {
  "url": "https://x.com/i/jobs/1914529810732474369"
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
	result, err := c.Run(ctx, "twitter/job", sandbase.Params{
		"url": "https://x.com/i/jobs/1914529810732474369",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twitter/job` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Job URL (e.g. https://x.com/i/jobs/1914529810732474369) or the bare numeric job id.  |

## Details

This endpoint retrieves data for a single job listing on Twitter (X). Returned fields include the role title, full text description, work arrangement, team, company profile info, and the external application link. Requests require either the complete listing URL or the standalone numeric job ID.

### Use cases

- Extract direct employer application links to route candidates to external job boards.
- Track open roles and hiring activity from specific company accounts.
- Collect job descriptions, requirements, and locations for employment data aggregation.
- Check whether a specific Twitter job link remains valid and active.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twitter/job" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://x.com/i/jobs/1914529810732474369"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Job URL (e.g. https://x.com/i/jobs/1914529810732474369) or the bare numeric job id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "applyUrl": "https://boards.greenhouse.io/neuralink/jobs/6550259003?gh_jid=6550259003",
    "companyId": "1750340242106884201",
    "companyLogo": "https://pbs.twimg.com/misc_img/1832099493933662208/AsbLJnCG?format=jpg&name=orig&cat=41",
    "companyName": "Neuralink",
    "description": "About Neuralink:\nWe are creating devices that enable a bi-directional interface with the brain. These devices allow us to restore movement to the paralyzed, ...",
    "id": "1914529810732474369",
    "location": "Austin, Texas, United States",
    "locationType": "onsite",
    "postedByHandle": "neuralink",
    "postedById": "895332160130891776",
    "team": "Brain Interfaces Hardware",
    "title": "Embedded Software Engineer, Implant Embedded Systems",
    "url": "https://x.com/i/jobs/1914529810732474369"
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `found` | Indicates whether the requested job listing was located. |
| `data.id` | The unique numeric identifier for the job post. |
| `data.title` | The role title of the job listing. |
| `data.description` | The full text description and role requirements. |
| `data.applyUrl` | The external URL where candidates submit their applications. |
| `data.companyName` | The name of the company hiring for the role. |
| `data.location` | The geographic location assigned to the job. |
| `data.locationType` | The workplace arrangement, such as onsite or remote. |
| `data.postedByHandle` | The Twitter screen name of the account associated with the listing. |

### Notes

- The url parameter accepts either a full URL formatted like https://x.com/i/jobs/1914529810732474369 or a bare numeric job ID.
- The found field returns false if the job ID does not match an existing listing.
- The applyUrl field typically points to an external applicant tracking system.

### Pricing

Billed at the data source's reported cost for the call, at most $0.0003 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twitter/job.json`](../../../catalog/models/twitter/job.json) · Store page: https://www.sandbase.ai/model/twitter/job
