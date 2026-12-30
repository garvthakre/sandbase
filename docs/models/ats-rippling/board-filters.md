# Rippling ATS job boards Board Filters API: pricing, parameters and code examples

`ats-rippling/board-filters` · data API · Rippling ATS job boards · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/rippling-ats-job-boards.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ats-rippling%2Fboard-filters#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before filtering list_jobs, or to see where and in which departments an employer is hiring at a glance.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ats-rippling%2Fboard-filters#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ats-rippling%2Fboard-filters#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ats-rippling/board-filters", "board_slug": "swimlane"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ats-rippling/board-filters', {'board_slug': 'swimlane'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ats-rippling/board-filters", {
  "board_slug": "swimlane"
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
	result, err := c.Run(ctx, "ats-rippling/board-filters", sandbase.Params{
		"board_slug": "swimlane",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ats-rippling/board-filters` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted board URL https://ats.rippling.com/<board_slug>/jobs. Pattern: ^https?://.  |
| `board_slug` | string |  | The employer's Rippling board slug (path segment of https://ats.rippling.com/<board_slug>/jobs). Case-insensitive. Exactly one of board_slug or url. Pattern: ^[A-Za-z0-9][A-Za-z0-9_-]{0,99}$.  |

## Details

This API returns the full list of valid departments and hiring locations configured on a company's Rippling ATS job board. It requires either the employer's board slug or the full Rippling board URL as input. The returned values provide the exact strings and codes needed to filter job searches.

### Use cases

- Populate dynamic department and location dropdowns in a job search interface.
- Retrieve valid filter parameters before querying [ats-rippling/list-jobs](list-jobs.md).
- Audit an employer's current geographic hiring presence and workplace policies like remote or on-site roles.
- Track changes in an organization's department structure and regional footprint over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ats-rippling/board-filters" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"board_slug": "swimlane"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `board_slug` | string | No | The employer's Rippling board slug (path segment of https://ats.rippling.com/<board_slug>/jobs). Case-insensitive. Exactly one of board_slug or url. Pattern: ^[A-Za-z0-9][A-Za-z0-9_-]{0,99}$. |
| `url` | string | No | A pasted board URL https://ats.rippling.com/<board_slug>/jobs. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "board_slug": "swimlane",
  "board_url": "https://ats.rippling.com/swimlane/jobs",
  "department_count": 3,
  "departments": [
    "Engineering"
  ],
  "departments_url": "https://ats.rippling.com/api/v2/board/swimlane/departments",
  "location_count": 3,
  "locations": [
    {
      "city": null,
      "country": "India",
      "country_code": "IN",
      "name": "India",
      "state": null,
      "state_code": null,
      "workplace_type": "REMOTE"
    }
  ],
  "locations_url": "https://ats.rippling.com/api/v2/board/swimlane/locations",
  "observed_at_ms": 1798442058588,
  "source": "ats.rippling.com"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `board_slug` | The unique identifier string of the Rippling job board. |
| `department_count` | The total number of departments returned in the departments array. |
| `departments[]` | A base department name that can be passed to department filters. |
| `location_count` | The total number of hiring location entries returned. |
| `locations[].name` | The human-readable display name of the hiring location. |
| `locations[].country_code` | The two-letter ISO country code of the location. |
| `locations[].city` | The municipality name, or null when the location is defined at the state or country level. |
| `locations[].workplace_type` | The work arrangement type for the location, such as REMOTE or ON_SITE. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the board data was fetched. |

### Notes

- Requests require exactly one identifier: provide either board_slug or url.
- Values from departments[] and locations[] map directly to the filter parameters accepted by [ats-rippling/list-jobs](list-jobs.md).
- Regional fields such as city, state, and state_code may be null for country-wide remote entries.
- Data comes from Rippling ATS job boards and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ats-rippling/board-filters.json`](../../../catalog/models/ats-rippling/board-filters.json) · Store page: https://www.sandbase.ai/model/ats-rippling/board-filters
