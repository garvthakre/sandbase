# Federal Register Agencies API: pricing, parameters and code examples

`federalregister/agencies` · data API · Federal Register · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-register.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=federalregister%2Fagencies#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolving an agency name to the slug `search_documents` and `facet_counts` take.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=federalregister%2Fagencies#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=federalregister%2Fagencies#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "federalregister/agencies"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('federalregister/agencies', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("federalregister/agencies", {});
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
	result, err := c.Run(ctx, "federalregister/agencies", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/federalregister/agencies` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `parent_slug` | string |  | Only children of this department (e.g. `transportation-department`). Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$.  |
| `name_contains` | string |  | Case-insensitive substring of the name or short name.  |
| `top_level_only` | boolean |  | Only agencies without a parent.  |
| `include_description` | boolean |  | Include the long description text (default false; the full list is ~470 agencies).  |

## Details

This API returns the list of approximately 470 federal agencies that publish notices, rules, and presidential documents in the Federal Register, including their identifiers, slugs, and organizational hierarchies. It accepts optional filtering parameters to search by name substring, restrict results to top-level organizations, or retrieve only the children of a specific parent department.

### Use cases

- Look up an agency's unique slug to use as a filter in [federalregister/search-documents](search-documents.md).
- Map parent-child relationships across federal departments and their subordinate bureaus or commissions.
- Resolve informal agency acronyms and short names to their canonical Federal Register agency IDs.
- Extract official agency homepage URLs and logo image links for display in public-facing dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/federalregister/agencies" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_description` | boolean | No | Include the long description text (default false; the full list is ~470 agencies). |
| `name_contains` | string | No | Case-insensitive substring of the name or short name. |
| `parent_slug` | string | No | Only children of this department (e.g. `transportation-department`). Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$. |
| `top_level_only` | boolean | No | Only agencies without a parent. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agencies": [
    {
      "agency_url": "",
      "child_ids": [],
      "child_slugs": [],
      "description": null,
      "id": 557,
      "json_url": "https://www.federalregister.gov/api/v1/agencies/557",
      "logo_url": null,
      "name": "ACTION",
      "parent_id": null,
      "recent_articles_url": "https://www.federalregister.gov/api/v1/documents?conditions%5Bagency_ids%5D%5B%5D=557&order=newest",
      "short_name": "ACTION",
      "slug": "action",
      "url": "https://www.federalregister.gov/agencies/action"
    }
  ],
  "count": 474,
  "observed_at_ms": 1798437642440,
  "source_url": "https://www.federalregister.gov/api/v1/agencies",
  "total_agencies": 474
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of agency records returned in the current response array. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the agency data was retrieved. |
| `total_agencies` | Total count of registered agencies available in the Federal Register directory. |
| `agencies[].id` | Numeric unique identifier for the agency. |
| `agencies[].name` | Full legal or official name of the federal agency. |
| `agencies[].short_name` | Abbreviated or short name for the agency, such as an acronym. |
| `agencies[].slug` | URL-safe slug used to identify the agency in query parameters and endpoints. |
| `agencies[].parent_id` | Numeric ID of the parent department, or null if the agency is a top-level entity. |
| `agencies[].child_ids` | List of numeric IDs corresponding to sub-agencies and bureaus under this agency. |
| `agencies[].recent_articles_url` | API endpoint URL configured to return the newest documents published by this agency. |

### Notes

- By default, `description` is returned as null for all entries; set `include_description` to true to include the complete descriptive text.
- The `parent_slug` parameter accepts kebab-case identifiers (matching `^[a-z0-9]+(-[a-z0-9]+)*$`) to filter for specific departmental sub-agencies.
- Agency slugs retrieved from this endpoint can be passed directly into [federalregister/facet-counts](facet-counts.md) and [federalregister/search-documents](search-documents.md).
- Data comes from Federal Register and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/federalregister/agencies.json`](../../../catalog/models/federalregister/agencies.json) · Store page: https://www.sandbase.ai/model/federalregister/agencies
