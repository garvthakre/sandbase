# NoDesk Company Details API: pricing, parameters and code examples

`nodesk/get-company` · data API · NoDesk · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nodesk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nodesk%2Fget-company#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Company details and its open roles after search_jobs or get_job returned a company slug, or for a pasted nodesk.co/remote-companies/{slug}/ URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nodesk%2Fget-company#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nodesk%2Fget-company#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nodesk/get-company", "slug": "crowdstrike"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nodesk/get-company', {'slug': 'crowdstrike'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nodesk/get-company", {
  "slug": "crowdstrike"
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
	result, err := c.Run(ctx, "nodesk/get-company", sandbase.Params{
		"slug": "crowdstrike",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nodesk/get-company` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Profile URL https://nodesk.co/remote-companies/{slug}/. Exactly one of slug or url.  |
| `slug` | string |  | Company slug, e.g. pulumi. Exactly one of slug or url. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$.  |

## Details

The NoDesk Get Company API retrieves a single company's profile information and its active remote job listings. It requires either a company slug or a full NoDesk company profile URL as input. The returned data includes company metadata, website links, branding assets, and an array of open positions.

### Use cases

- Displaying detailed company information and active job openings on an employer directory page.
- Fetching a company's profile after obtaining its slug from [nodesk/search-jobs](search-jobs.md) or [nodesk/get-job](get-job.md).
- Resolving a shared NoDesk company URL into structured organization and hiring data.
- Collecting job slugs for specific organizations to batch query full job descriptions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nodesk/get-company" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "crowdstrike"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | No | Company slug, e.g. pulumi. Exactly one of slug or url. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$. |
| `url` | string | No | Profile URL https://nodesk.co/remote-companies/{slug}/. Exactly one of slug or url. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "description": "CrowdStrike - SaaS endpoint protection, threat intelligence",
  "logo_url": "https://nodesk.co/remote-companies/assets/logos/crowdstrike.1632b0ff3a6ab2076a19694c582f255d803461bed4f80e28861171ece9d86797.jpg",
  "name": "CrowdStrike",
  "observed_at_ms": 1798442806396,
  "open_positions": [
    {
      "location": "US",
      "role": "Engineering",
      "slug": "crowdstrike-detection-engineer-iii-falcon-complete-remote",
      "title": "Detection Engineer III, Falcon Complete (Remote)",
      "url": "https://nodesk.co/remote-jobs/crowdstrike-detection-engineer-iii-falcon-complete-remote/"
    }
  ],
  "slug": "crowdstrike",
  "social_urls": [
    "https://x.com/crowdstrike"
  ],
  "source_url": "https://nodesk.co/remote-companies/crowdstrike/",
  "tagline": "SaaS endpoint protection, threat intelligence",
  "website": "https://www.crowdstrike.com/en-us/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The official name of the company. |
| `slug` | The lowercase URL slug identifier for the company. |
| `tagline` | A brief summary describing the company's business or focus. |
| `website` | The direct URL to the company's official homepage. |
| `logo_url` | The absolute URL pointing to the company's hosted logo image. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the profile data was observed. |
| `social_urls[]` | A list of URLs linking to the company's official social media profiles. |
| `open_positions[].title` | The job title of an active remote position at the company. |
| `open_positions[].role` | The departmental category or functional role of the position, such as Engineering. |
| `open_positions[].slug` | The unique job slug that can be queried with [nodesk/get-job](get-job.md). |

### Notes

- The request must supply exactly one identifier: either the `slug` parameter matching pattern `^[a-z0-9]+(-[a-z0-9]+)*$` or the full `url` parameter.
- Each entry in `open_positions` includes a job `slug` that can be passed directly to [nodesk/get-job](get-job.md) for complete posting details.
- If a company has no active remote postings listed, `open_positions` will return as an empty array.
- Data comes from NoDesk and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nodesk/get-company.json`](../../../catalog/models/nodesk/get-company.json) · Store page: https://www.sandbase.ai/model/nodesk/get-company
