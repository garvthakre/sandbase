# O*NET OnLine Occupation Directory API: pricing, parameters and code examples

`onetonline/list-occupations` · data API · O*NET OnLine · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/o-net-online.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=onetonline%2Flist-occupations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse or enumerate occupations in a job family (15 = Computer and Mathematical, 29 = Healthcare Practitioners) or at a preparation level (Job Zone 1-5), or check a code's official title.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=onetonline%2Flist-occupations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=onetonline%2Flist-occupations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "onetonline/list-occupations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('onetonline/list-occupations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("onetonline/list-occupations", {});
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
	result, err := c.Run(ctx, "onetonline/list-occupations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/onetonline/list-occupations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Page size (default 100).  |
| `offset` | number |  | Zero-based offset (next_offset of the previous page).  |
| `job_zone` | number |  | Only occupations in this Job Zone (zones 1 and 2 are listed together by O*NET).  |
| `job_family` | string |  | Two-digit SOC major group, e.g. 15 or 29.  |
| `title_contains` | string |  | Case-insensitive substring of the occupation title.  |

## Details

This API returns the O*NET-SOC occupation catalog, providing occupation codes, standardized titles, Job Zone classifications, and data availability flags. It accepts optional filters including two-digit SOC job family, Job Zone level, and title substrings, and supports offset-based pagination.

### Use cases

- Populating standardized job title and SOC code picker menus in HR and recruiting software.
- Filtering occupations by Job Zone to identify roles that match specific education or experience levels.
- Enumerating all occupations within a specific SOC major group, such as Healthcare Practitioners or Computer and Mathematical roles.
- Looking up the official O*NET title and data status for a known SOC code.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/onetonline/list-occupations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `job_family` | string | No | Two-digit SOC major group, e.g. 15 or 29. |
| `job_zone` | number | No | Only occupations in this Job Zone (zones 1 and 2 are listed together by O*NET). |
| `limit` | number | No | Page size (default 100). |
| `offset` | number | No | Zero-based offset (next_offset of the previous page). |
| `title_contains` | string | No | Case-insensitive substring of the occupation title. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "This includes information from O*NET OnLine by the U.S. Department of Labor, Employment and Training Administration (USDOL/ETA). Used under the CC BY 4.0 lic...",
  "count": 100,
  "license_url": "https://www.onetonline.org/help/license",
  "next_offset": 100,
  "observed_at_ms": 1798441430624,
  "occupations": [
    {
      "code": "13-2011.00",
      "has_data": true,
      "job_zone": "4",
      "title": "Accountants and Auditors",
      "url": "https://www.onetonline.org/link/summary/13-2011.00"
    }
  ],
  "offset": 0,
  "source_url": "https://www.onetonline.org/find/all/All_Occupations.csv?fmt=csv",
  "total": 1016
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of occupations matching the query across all pages. |
| `count` | Number of occupation items returned in the current response page. |
| `offset` | Zero-based starting index for the current page of results. |
| `next_offset` | Offset value to supply in the subsequent request to fetch the next page of results. |
| `occupations[].code` | Standard O*NET-SOC code formatted as XX-XXXX.XX. |
| `occupations[].title` | Official title of the occupation. |
| `occupations[].job_zone` | Required preparation level classification, reported as a string such as '1-2', '3', '4', or '5'. |
| `occupations[].has_data` | Boolean flag indicating whether detailed survey data exists for this occupation in O*NET. |
| `occupations[].url` | Direct URL to the occupation's summary report on the O*NET OnLine website. |

### Notes

- Filter by `job_family` using a two-digit major group code (such as '15' or '29'), or by `title_contains` for case-insensitive title matching.
- Results are paginated using `offset` and `limit`, with `limit` defaulting to 100 records per response.
- For relevance-ranked keyword searching instead of catalog listing, use [onetonline/search-occupations](search-occupations.md).
- To view detailed tasks, skills, and knowledge attributes for a specific occupation code, call [onetonline/get-occupation](get-occupation.md).
- Data comes from O*NET OnLine and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/onetonline/list-occupations.json`](../../../catalog/models/onetonline/list-occupations.json) · Store page: https://www.sandbase.ai/model/onetonline/list-occupations
