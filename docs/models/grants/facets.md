# Grants.gov Facets API: pricing, parameters and code examples

`grants/facets` · data API · Grants.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/grants-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=grants%2Ffacets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Filter vocabularies with live hit counts: statuses, agency codes (with sub-agencies), eligibility codes, funding categories and instruments.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=grants%2Ffacets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=grants%2Ffacets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "grants/facets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('grants/facets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("grants/facets", {});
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
	result, err := c.Run(ctx, "grants/facets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/grants/facets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Query.  |
| `statuses` | array |  | Statuses.  |

## Details

This endpoint returns available filter categories and vocabulary codes from Grants.gov along with live hit counts for matching grant opportunities. It accepts an optional search query string and an array of opportunity status codes to calculate scoped facet totals. The response organizes counts across agencies, sub-agencies, applicant eligibility codes, funding categories, funding instruments, and statuses.

### Use cases

- Populate faceted navigation menus and filter sidebars with live result counts in grant search interfaces.
- Retrieve valid agency and sub-agency identifier codes to pass into search filters.
- Inspect the distribution of available funding opportunities across applicant eligibility types.
- Determine the number of open versus closed or archived grants before running detailed searches.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/grants/facets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Query. |
| `statuses` | array<string> | No | Statuses. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agencies": [
    {
      "count": 2,
      "id": "AC",
      "name": "AmeriCorps",
      "sub_agencies": []
    }
  ],
  "complete": true,
  "eligibilities": [
    {
      "count": 732,
      "id": "02",
      "name": "City or township governments"
    }
  ],
  "funding_categories": [
    {
      "count": 67,
      "id": "AG",
      "name": "Agriculture"
    }
  ],
  "funding_instruments": [
    {
      "count": 553,
      "id": "CA",
      "name": "Cooperative Agreement"
    }
  ],
  "next_cursor": null,
  "operation": "facets",
  "records": [],
  "retrieved_at": "2026-12-28T06:03:09Z",
  "schema_version": "1.0.0",
  "source_updated_at": null,
  "statuses": [
    {
      "count": 804,
      "id": "posted",
      "name": "posted"
    }
  ],
  "total_hits": 1352,
  "upstream_requests": 1,
  "warnings": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `agencies[].id` | Identifier code for the top-level federal awarding agency, such as USDA or DOC. |
| `agencies[].count` | Total number of matching grant opportunities associated with the agency. |
| `agencies[].sub_agencies[].id` | Identifier code for a sub-agency or division within the parent agency. |
| `eligibilities[].id` | Two-digit code representing an applicant eligibility group, such as 01 for county governments. |
| `funding_categories[].id` | Two-letter code designating the funding category, such as AG for agriculture. |
| `funding_instruments[].id` | Code designating the funding mechanism, such as G for grant or CA for cooperative agreement. |
| `statuses[].id` | Status name indicating the lifecycle state of the grant opportunity, such as posted, closed, or archived. |
| `total_hits` | Total number of grant records matching the supplied query and status filters. |
| `retrieved_at` | ISO 8601 UTC timestamp indicating when the facet data was generated. |

### Notes

- Sending an empty request body `{}` calculates facet counts across all indexed grant opportunities without filter restrictions.
- Facet IDs returned in this response can be used as filter criteria in [grants/search](search.md).
- The `records` array remains empty on this endpoint; fetch individual opportunities using [grants/detail](detail.md).
- Data comes from Grants.gov and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/grants/facets.json`](../../../catalog/models/grants/facets.json) · Store page: https://www.sandbase.ai/model/grants/facets
