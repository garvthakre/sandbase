# Freep interim assignments List Assignments API: pricing, parameters and code examples

`freep-nl/list-assignments` · data API · Freep interim assignments · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/freep-interim-assignments.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=freep-nl%2Flist-assignments#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

A complete export or a category / province slice of currently open Dutch public-sector interim assignments; the slug of every item feeds get_assignment.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=freep-nl%2Flist-assignments#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=freep-nl%2Flist-assignments#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "freep-nl/list-assignments"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('freep-nl/list-assignments', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("freep-nl/list-assignments", {});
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
	result, err := c.Run(ctx, "freep-nl/list-assignments", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/freep-nl/list-assignments` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | Opaque continuation from a previous page's `next_cursor` (an offset into the filtered, newest-first result set). Omit for the first page.  |
| `segment` | string |  | Exact segment (category) name as the site spells it, e.g. `ICT Informatievoorziening`, `Juridisch`, `Financieel Economisch` (24 values; the `available_segments` facet of list_assignments lists them with counts).…  |
| `province` | string |  | Dutch province name as the site spells it, e.g. `Utrecht`, `Zuid-Holland`, `Noord-Brabant` (the `available_provinces` facet lists the ones in use). Matched case-insensitively after trimming.  |
| `page_size` | number |  | Items per page (default 50, max 200).  |

## Details

Returns all active Dutch public-sector interim assignments listed on Freep, ordered newest first. It supports optional filtering by province and segment category, alongside cursor-based pagination. An empty request body returns the initial page of the entire open assignment catalog along with facet counts.

### Use cases

- Exporting all open Dutch interim assignments to synchronize an external job board.
- Collecting assignment slugs to retrieve detailed requirement profiles using [freep-nl/get-assignment](get-assignment.md).
- Filtering open public-sector IT contracts within a specific province such as Utrecht.
- Auditing available contract categories and province distributions via facet counts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/freep-nl/list-assignments" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Opaque continuation from a previous page's `next_cursor` (an offset into the filtered, newest-first result set). Omit for the first page. |
| `page_size` | number | No | Items per page (default 50, max 200). |
| `province` | string | No | Dutch province name as the site spells it, e.g. `Utrecht`, `Zuid-Holland`, `Noord-Brabant` (the `available_provinces` facet lists the ones in use). Matched case-insensitively after trimming. |
| `segment` | string | No | Exact segment (category) name as the site spells it, e.g. `ICT Informatievoorziening`, `Juridisch`, `Financieel Economisch` (24 values; the `available_segments` facet of list_assignments lists them with counts). Matched case-insensitively after trimming. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "assignments": [
    {
      "api_url": "https://api.freep.nl/v1/assignment/project-management-officer-26/",
      "company_logo": "https://freepapi-assets.s3.amazonaws.com/media/logos/None/Ministerie_van_Defensie.jpg",
      "company_name": "Ministerie van Defensie",
      "created_date": "2026-12-28T12:15:38.390304+01:00",
      "deta": true,
      "hours": 32,
      "id": 108373,
      "location_province": "Utrecht",
      "rate_max": "0",
      "rate_max_eur": null,
      "segment": "Administratief Secretarieel",
      "slug": "project-management-officer-26",
      "title": "Project management officer",
      "url": "https://www.freep.nl/opdracht/project-management-officer-26"
    }
  ],
  "available_provinces": [
    {
      "count": 121,
      "name": "Gelderland"
    }
  ],
  "available_segments": [
    {
      "count": 118,
      "name": "ICT Informatievoorziening"
    }
  ],
  "count": 50,
  "listing_url": "https://api.freep.nl/v1/assignments",
  "next_cursor": "50",
  "observed_at_ms": 1798473100364,
  "offset": 0,
  "province": null,
  "segment": null,
  "site_total": 611,
  "total_count": 611
}
```

### Response fields

| Field | Meaning |
|---|---|
| `assignments[].id` | Unique integer identifier for the assignment on Freep. |
| `assignments[].slug` | URL-safe identifier string used to fetch detailed assignment information. |
| `assignments[].title` | Job title of the interim assignment. |
| `assignments[].company_name` | Name of the hiring public-sector organization or ministry. |
| `assignments[].created_date` | Publication timestamp formatted in ISO 8601 with a timezone offset. |
| `assignments[].hours` | Expected working time in hours per week. |
| `assignments[].rate_max_eur` | Maximum hourly rate in euros as an integer, or null if unstated or zero. |
| `assignments[].deta` | Boolean flag indicating whether the contract is for secondment (detachering). |
| `available_segments[].count` | Total count of active assignments currently available under the specific segment name. |
| `next_cursor` | Opaque cursor string representing the offset to pass into subsequent requests, or null when at the end of the list. |

### Notes

- Pagination uses `cursor` from `next_cursor` and accepts `page_size` between 1 and 200 (default 50).
- Filter strings for `province` and `segment` are matched case-insensitively against valid names listed in `available_provinces` and `available_segments`.
- `total_count` reflects the count matching your applied filters, while `site_total` provides the overall count of all open assignments across the site.
- Use the `slug` field from any returned assignment to retrieve complete job specifications with [freep-nl/get-assignment](get-assignment.md).
- Data comes from Freep interim assignments and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/freep-nl/list-assignments.json`](../../../catalog/models/freep-nl/list-assignments.json) · Store page: https://www.sandbase.ai/model/freep-nl/list-assignments
