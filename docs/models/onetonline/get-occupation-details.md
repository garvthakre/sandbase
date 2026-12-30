# O*NET OnLine Get Occupation Details API: pricing, parameters and code examples

`onetonline/get-occupation-details` · data API · O*NET OnLine · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/o-net-online.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=onetonline%2Fget-occupation-details#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When get_occupation's summary lists are not enough: importance scores, complete lists (all technology examples), or the relatedness tier of related occupations for one O*NET-SOC code.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=onetonline%2Fget-occupation-details#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=onetonline%2Fget-occupation-details#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "onetonline/get-occupation-details", "code": "15-1252.00", "section": "tasks"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('onetonline/get-occupation-details', {'code': '15-1252.00', 'section': 'tasks'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("onetonline/get-occupation-details", {
  "code": "15-1252.00",
  "section": "tasks"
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
	result, err := c.Run(ctx, "onetonline/get-occupation-details", sandbase.Params{
		"code": "15-1252.00",
		"section": "tasks",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/onetonline/get-occupation-details` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `code` | string | yes | O*NET-SOC code such as 15-1252.00 (or SOC 15-1252).  |
| `section` | string | yes | Which details table to read.  |

## Details

Returns the complete data table behind a single section of an O*NET occupation report, including scores, categories, and itemized listings. It requires an O*NET-SOC occupation code and the target section identifier such as tasks or skills.

### Use cases

- Ranking occupation tasks by numeric importance score and filtering by core versus supplemental duties.
- Extracting the full inventory of technology skills and software tools used in a specific occupation.
- Analyzing detailed importance and level ratings for skills, knowledge, and abilities to build training curricula.
- Reviewing related occupations categorized by their assigned relatedness tier.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/onetonline/get-occupation-details" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code": "15-1252.00", "section": "tasks"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code` | string | Yes | O*NET-SOC code such as 15-1252.00 (or SOC 15-1252). |
| `section` | string | Yes | Which details table to read. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "This includes information from O*NET OnLine by the U.S. Department of Labor, Employment and Training Administration (USDOL/ETA). Used under the CC BY 4.0 lic...",
  "code": "15-1252.00",
  "columns": [
    "importance"
  ],
  "count": 17,
  "license_url": "https://www.onetonline.org/help/license",
  "observed_at_ms": 1798442832042,
  "rows": [
    {
      "category": "Core",
      "importance": 77,
      "task": "Analyze user needs and software requirements to determine feasibility of design within time and cost constraints."
    }
  ],
  "section": "tasks",
  "section_title": "Tasks",
  "source_url": "https://www.onetonline.org/link/table/details/tk/15-1252.00/Tasks_15_1252_00.csv?fmt=csv&s=IM&t=-10"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code` | The O*NET-SOC code for the queried occupation. |
| `section` | The identifier of the requested data table, such as 'tasks'. |
| `section_title` | The human-readable title of the returned section. |
| `count` | The total number of row entries returned in the table. |
| `columns[]` | List of column field names present in the section's row objects. |
| `rows[]` | Array of data records for the requested section. |
| `rows[].importance` | Numeric rating indicating the importance of the item to the occupation. |
| `rows[].category` | Classification label for the item, such as 'Core' or 'Supplemental'. |
| `rows[].task` | Descriptive text outlining the specific work duty. |
| `observed_at_ms` | Unix timestamp in milliseconds when the table data was fetched. |

### Notes

- The `code` parameter accepts full O*NET-SOC codes like '15-1252.00' or base SOC codes like '15-1252'.
- The keys inside each object in `rows[]` depend on the requested `section` and match the names listed in `columns[]`.
- To retrieve a summary of an occupation across all sections without full scoring tables, use [onetonline/get-occupation](get-occupation.md).
- Data comes from O*NET OnLine and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/onetonline/get-occupation-details.json`](../../../catalog/models/onetonline/get-occupation-details.json) · Store page: https://www.sandbase.ai/model/onetonline/get-occupation-details
