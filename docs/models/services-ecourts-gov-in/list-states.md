# India eCourts district court services List States API: pricing, parameters and code examples

`services-ecourts-gov-in/list-states` · data API · India eCourts district court services · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/india-ecourts-district-court-services.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=services-ecourts-gov-in%2Flist-states#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need a state_code for list_districts, or want to know which states/UTs the portal serves.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=services-ecourts-gov-in%2Flist-states#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=services-ecourts-gov-in%2Flist-states#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "services-ecourts-gov-in/list-states"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('services-ecourts-gov-in/list-states', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("services-ecourts-gov-in/list-states", {});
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
	result, err := c.Run(ctx, "services-ecourts-gov-in/list-states", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/services-ecourts-gov-in/list-states` with the body above minus `model`.

## Details

Returns the list of Indian states and union territories covered by the district court portal along with their assigned numeric identifier codes. The endpoint requires no input parameters and serves as the initial step in the geographic hierarchy lookup for court cases.

### Use cases

- Obtaining the state_code values required as inputs for querying district listings.
- Checking which Indian states and union territories are supported by the district court service.
- Populating state selection dropdowns in legal research interfaces and case management portals.
- Initializing location hierarchy tables for legal data indexing and court tracking systems.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/services-ecourts-gov-in/list-states" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1798473554837,
  "source_url": "https://services.ecourts.gov.in/ecourtindia_v6/?p=casestatus/index",
  "states": [
    {
      "name": "Andaman and Nicobar",
      "state_code": "28"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observed_at_ms` | Unix timestamp in milliseconds recording when the state list was retrieved. |
| `source_url` | The exact eCourts portal URL from which the state data was gathered. |
| `states` | List of all states and union territories available on the district court portal. |
| `states[].name` | The common English name of the state or union territory. |
| `states[].state_code` | The numeric identifier string used to represent this state in downstream court calls. |

### Notes

- This request accepts an empty JSON object `{}` and requires no query or body parameters.
- The returned `state_code` is formatted as a numeric string and is required when calling [services-ecourts-gov-in/list-districts](list-districts.md).
- Results are not paginated; all supported states and union territories are returned in a single array.
- Data comes from India eCourts district court services and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/services-ecourts-gov-in/list-states.json`](../../../catalog/models/services-ecourts-gov-in/list-states.json) · Store page: https://www.sandbase.ai/model/services-ecourts-gov-in/list-states
