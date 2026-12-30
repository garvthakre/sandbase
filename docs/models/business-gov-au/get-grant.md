# Australian Government Business Portal Get Grant API: pricing, parameters and code examples

`business-gov-au/get-grant` · data API · Australian Government Business Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/australian-government-business-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=business-gov-au%2Fget-grant#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading eligibility rules, funding amounts, and application details for a grant returned by list_grants.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=business-gov-au%2Fget-grant#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=business-gov-au%2Fget-grant#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "business-gov-au/get-grant", "slug": "10000-gigs-the-victorian-gig-fund"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('business-gov-au/get-grant', {'slug': '10000-gigs-the-victorian-gig-fund'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("business-gov-au/get-grant", {
  "slug": "10000-gigs-the-victorian-gig-fund"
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
	result, err := c.Run(ctx, "business-gov-au/get-grant", sandbase.Params{
		"slug": "10000-gigs-the-victorian-gig-fund",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/business-gov-au/get-grant` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `slug` | string | yes | Grant slug (e.g. 10000-gigs-the-victorian-gig-fund).  |

## Details

This API retrieves full details for a specific Australian Government business grant or support program. It accepts a unique grant slug and returns the program title, overview, complete body text, paragraph metrics, and source URL.

### Use cases

- Display detailed eligibility rules and funding limits for a grant selected from a search list.
- Ingest full grant guidelines into an internal database for automated business qualification matching.
- Extract grant terms and instructions into a markdown or plain-text document for client advisory reports.
- Direct users to the official government program application page using the canonical source link.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/business-gov-au/get-grant" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "10000-gigs-the-victorian-gig-fund"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | Yes | Grant slug (e.g. 10000-gigs-the-victorian-gig-fund). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body_text": "Grants of up to $5,500 to present 10 gigs or up to $11,000 to present 20 gigs.\n\nLicensed music venues state-wide and local venues (outer-metro and regional V...",
  "description": "Find out how to get funding for a live music venue.",
  "paragraph_count": 6,
  "slug": "10000-gigs-the-victorian-gig-fund",
  "source_url": "https://business.gov.au/grants-and-programs/10000-gigs-the-victorian-gig-fund",
  "title": "Funding for Victorian live music venues"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `body_text` | Full text content of the grant listing, with paragraphs separated by newline characters. |
| `description` | Short summary describing the purpose and audience of the grant. |
| `paragraph_count` | Total count of text paragraphs parsed from the grant listing body. |
| `slug` | URL-friendly grant identifier string matching the request parameter. |
| `source_url` | Full web URL to the live grant page on business.gov.au. |
| `title` | Official headline or program name of the grant. |

### Notes

- You can find valid grant slugs by querying [business-gov-au/list-grants](list-grants.md).
- The `slug` parameter must be an exact match to the URL segment used on business.gov.au.
- The `body_text` field contains plain text stripped of HTML tags, retaining newline characters for structure.
- Data comes from Australian Government Business Portal and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/business-gov-au/get-grant.json`](../../../catalog/models/business-gov-au/get-grant.json) · Store page: https://www.sandbase.ai/model/business-gov-au/get-grant
