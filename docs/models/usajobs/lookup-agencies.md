# USAJOBS federal job announcements Lookup Agencies API: pricing, parameters and code examples

`usajobs/lookup-agencies` · data API · USAJOBS federal job announcements · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/usajobs-federal-job-announcements.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=usajobs%2Flookup-agencies#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need the agency or department code for search_announcements or salary_summary, for example the code for the National Park Service or every Department of Veterans Affairs agency.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=usajobs%2Flookup-agencies#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=usajobs%2Flookup-agencies#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "usajobs/lookup-agencies", "query": "National Park Service"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('usajobs/lookup-agencies', {'query': 'National Park Service'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("usajobs/lookup-agencies", {
  "query": "National Park Service"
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
	result, err := c.Run(ctx, "usajobs/lookup-agencies", sandbase.Params{
		"query": "National Park Service",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/usajobs/lookup-agencies` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Default 25.  |
| `query` | string |  | Words in the agency name, or an exact code or acronym (e.g. 'park service', IN10, VBA).  |
| `department_code` | string |  | List agencies in this department (e.g. VA). Pattern: ^\s*[A-Za-z0-9]{2,8}\s*$.  |
| `include_disabled` | boolean |  | Include retired codes.  |

## Details

This API returns USAJOBS hiring agency and department codes, acronyms, parent department associations, and active status indicators. It accepts search keywords, acronyms, or exact codes via the query parameter, or a parent department code to list all child agencies. You can also specify result limits and choose whether to include retired agency codes.

### Use cases

- Resolve an agency name or acronym like "NPS" to its internal USAJOBS agency code.
- List all active sub-agency codes operating under a parent department code like "VA".
- Obtain agency identifiers to filter job queries in [usajobs/search-announcements](search-announcements.md).
- Find valid department codes for querying compensation statistics in [usajobs/salary-summary](salary-summary.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/usajobs/lookup-agencies" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "National Park Service"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `department_code` | string | No | List agencies in this department (e.g. VA). Pattern: ^\s*[A-Za-z0-9]{2,8}\s*$. |
| `include_disabled` | boolean | No | Include retired codes. |
| `limit` | number | No | Default 25. |
| `query` | string | No | Words in the agency name, or an exact code or acronym (e.g. 'park service', IN10, VBA). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agencies": [
    {
      "acronym": "NPS",
      "code": "IN10",
      "department": "Department of the Interior",
      "department_code": "IN",
      "disabled": false,
      "is_department": false,
      "name": "National Park Service"
    }
  ],
  "observed_at_ms": 1798442771631,
  "source": "USAJOBS (U.S. Office of Personnel Management), Historic JOA public data API at data.usajobs.gov",
  "total_matches": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `agencies[].code` | The unique USAJOBS identifier for the agency or sub-agency, such as "IN10". |
| `agencies[].name` | The full official name of the hiring agency or organization. |
| `agencies[].acronym` | The official acronym for the agency, such as "NPS". |
| `agencies[].department` | The full name of the parent department the agency reports to. |
| `agencies[].department_code` | The short code representing the parent department, such as "IN". |
| `agencies[].is_department` | Boolean flag indicating whether this record represents a top-level department rather than a sub-agency. |
| `agencies[].disabled` | Boolean flag indicating whether this agency code has been retired from active use. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the dataset response was generated. |
| `total_matches` | The total number of agency records matching the query parameters. |

### Notes

- The `department_code` parameter accepts an alphanumeric string between 2 and 8 characters.
- Retired agency codes are excluded by default unless `include_disabled` is set to `true`.
- The `limit` parameter caps the number of records returned and defaults to 25.
- Agency and department codes retrieved from this endpoint can be used as filters in [usajobs/search-announcements](search-announcements.md).
- Data comes from USAJOBS federal job announcements and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/usajobs/lookup-agencies.json`](../../../catalog/models/usajobs/lookup-agencies.json) · Store page: https://www.sandbase.ai/model/usajobs/lookup-agencies
