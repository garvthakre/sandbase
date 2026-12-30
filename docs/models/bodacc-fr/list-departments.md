# BODACC List Departments API: pricing, parameters and code examples

`bodacc-fr/list-departments` · data API · BODACC · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bodacc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bodacc-fr%2Flist-departments#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To translate a department name to the code the search filter needs, or a code in an announcement to its region.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bodacc-fr%2Flist-departments#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bodacc-fr%2Flist-departments#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bodacc-fr/list-departments"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bodacc-fr/list-departments', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bodacc-fr/list-departments", {});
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
	result, err := c.Run(ctx, "bodacc-fr/list-departments", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bodacc-fr/list-departments` with the body above minus `model`.

## Details

This API returns a list of French departments alongside their official names, administrative types, and parent regions. It takes no request parameters. The returned codes provide the valid values accepted by announcement search filters.

### Use cases

- Find the department code required by the department filter in [bodacc-fr/search-announcements](search-announcements.md).
- Resolve a department code found in an announcement back to its full name and administrative region.
- Populate geographic filter dropdowns or autocomplete inputs in user-facing search forms.
- Group BODACC notice data by administrative region using the mapped region codes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bodacc-fr/list-departments" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 105,
  "departments": [
    {
      "code": "01",
      "kind": "département",
      "name": "Ain",
      "region_code": 84,
      "region_name": "Auvergne-Rhône-Alpes"
    }
  ],
  "observed_at_ms": 1798441437825,
  "source": "bodacc.fr"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of department entries returned in the response. |
| `departments[]` | List of French department reference objects. |
| `departments[].code` | Official French department code as a string, preserving leading zeros. |
| `departments[].kind` | Administrative classification of the territory, such as département. |
| `departments[].name` | Official name of the French department. |
| `departments[].region_code` | Numeric identifier for the parent administrative region. |
| `departments[].region_name` | Official name of the parent administrative region. |
| `observed_at_ms` | Unix timestamp in milliseconds when the dataset was observed. |
| `source` | Origin domain identifier for the reference dataset. |

### Notes

- This endpoint requires no request body or query parameters and returns all departments in a single call without pagination.
- Department codes are formatted as strings (such as "01") to retain leading zeros and support alphanumeric designations.
- The values in `departments[].code` can be passed directly to the `department` filter in [bodacc-fr/search-announcements](search-announcements.md).
- Data comes from BODACC and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bodacc-fr/list-departments.json`](../../../catalog/models/bodacc-fr/list-departments.json) · Store page: https://www.sandbase.ai/model/bodacc-fr/list-departments
