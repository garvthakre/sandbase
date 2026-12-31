# Federal Register Agency Details API: pricing, parameters and code examples

`federalregister/get-agency` · data API · Federal Register · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-register.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=federalregister%2Fget-agency#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Agency detail or resolving a numeric agency id (as in `search_conditions.agency_ids`) to its slug.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=federalregister%2Fget-agency#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=federalregister%2Fget-agency#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "federalregister/get-agency", "agency": "federal-aviation-administration"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('federalregister/get-agency', {'agency': 'federal-aviation-administration'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("federalregister/get-agency", {
  "agency": "federal-aviation-administration"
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
	result, err := c.Run(ctx, "federalregister/get-agency", sandbase.Params{
		"agency": "federal-aviation-administration",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/federalregister/get-agency` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `agency` | string | yes | Agency slug (`federal-aviation-administration`) or numeric id (`159`). Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$.  |

## Details

This API retrieves metadata for an individual agency listed in the Federal Register, including its formal name, acronym, description, and organizational hierarchy. It requires a single identifier passed as either a URL-safe text slug or a numeric agency ID.

### Use cases

- Resolving numeric agency IDs returned in document search results to full agency names and slugs.
- Displaying an agency profile featuring its official overview, logo, and external website.
- Mapping federal organizational hierarchies using parent and child agency relationships.
- Fetching pre-built Federal Register API query URLs for an agency's recent publications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/federalregister/get-agency" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"agency": "federal-aviation-administration"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agency` | string | Yes | Agency slug (`federal-aviation-administration`) or numeric id (`159`). Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agency_url": "http://www.faa.gov/",
  "child_ids": [],
  "child_slugs": [],
  "description": "The Federal Aviation Administration (FAA), formerly the Federal Aviation Agency, was established by the Federal Aviation Act of 1958 (72 Stat. 731). The agen...",
  "id": 159,
  "json_url": null,
  "logo_url": "https://agency-logos.federalregister.gov/159/medium.png?1321993036",
  "name": "Federal Aviation Administration",
  "observed_at_ms": 1798437642201,
  "parent_id": 492,
  "recent_articles_url": "https://www.federalregister.gov/api/v1/documents?conditions%5Bagency_ids%5D%5B%5D=159&order=newest",
  "short_name": "FAA",
  "slug": "federal-aviation-administration",
  "source_url": "https://www.federalregister.gov/api/v1/agencies/federal-aviation-administration",
  "url": "https://www.federalregister.gov/agencies/federal-aviation-administration"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique numeric identifier for the agency. |
| `slug` | URL-friendly string identifier formatted in lowercase with hyphens. |
| `name` | Full official name of the agency. |
| `short_name` | Standard agency acronym or abbreviated name, such as FAA. |
| `description` | Text summary outlining the agency's statutory authority, background, and responsibilities. |
| `agency_url` | Web address of the agency's primary external website. |
| `logo_url` | URL pointing to the hosted image of the agency's logo. |
| `parent_id` | Numeric identifier of the parent department or agency, or null if it is a top-level entity. |
| `recent_articles_url` | Federal Register API URL pre-filtered to return the agency's most recent published documents. |

### Notes

- The `agency` parameter accepts either a hyphenated text slug (e.g., `federal-aviation-administration`) or a numeric ID string (e.g., `159`).
- To obtain a full directory of agencies and identifiers, query [federalregister/agencies](agencies.md).
- The returned `id` can be used to filter document searches by agency in [federalregister/search-documents](search-documents.md).
- Data comes from Federal Register and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/federalregister/get-agency.json`](../../../catalog/models/federalregister/get-agency.json) · Store page: https://www.sandbase.ai/model/federalregister/get-agency
