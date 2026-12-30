# India eCourts district court services List Districts API: pricing, parameters and code examples

`services-ecourts-gov-in/list-districts` · data API · India eCourts district court services · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/india-ecourts-district-court-services.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=services-ecourts-gov-in%2Flist-districts#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a state_code from list_states and need a dist_code for list_court_complexes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=services-ecourts-gov-in%2Flist-districts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=services-ecourts-gov-in%2Flist-districts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "services-ecourts-gov-in/list-districts", "state_code": "26"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('services-ecourts-gov-in/list-districts', {'state_code': '26'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("services-ecourts-gov-in/list-districts", {
  "state_code": "26"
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
	result, err := c.Run(ctx, "services-ecourts-gov-in/list-districts", sandbase.Params{
		"state_code": "26",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/services-ecourts-gov-in/list-districts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `state_code` | string | yes | Numeric state code from list_states (e.g. "26" for Delhi). Pattern: ^[0-9]{1,3}$.  |

## Details

This API returns the list of court districts for a specific Indian state or union territory along with their corresponding district codes. It accepts a single numeric state code as input. The output provides the identifiers necessary for deeper jurisdictional lookups.

### Use cases

- Populate district selection menus in legal practice management software.
- Obtain a dist_code required to look up court complexes for a given state.
- Map judicial district boundaries and internal identifiers within Indian states.
- Validate district existence before executing case status or establishment searches.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/services-ecourts-gov-in/list-districts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"state_code": "26"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `state_code` | string | Yes | Numeric state code from list_states (e.g. "26" for Delhi). Pattern: ^[0-9]{1,3}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "districts": [
    {
      "dist_code": "8",
      "name": "Central"
    }
  ],
  "observed_at_ms": 1798473549440,
  "source_url": "https://services.ecourts.gov.in/ecourtindia_v6/?p=casestatus/index",
  "state_code": "26"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `districts[]` | List of court districts registered under the specified state. |
| `districts[].dist_code` | Numeric identifier representing the district within the state. |
| `districts[].name` | Official name of the district court jurisdiction. |
| `observed_at_ms` | Unix timestamp in milliseconds when the district records were retrieved. |
| `source_url` | Target URL on the eCourts services portal where the data originates. |
| `state_code` | Numeric string representing the state code supplied in the query. |

### Notes

- The state_code parameter must be a numeric string matching the pattern ^[0-9]{1,3}$.
- Valid state_code values can be retrieved using [services-ecourts-gov-in/list-states](list-states.md).
- The resulting dist_code values can be passed into [services-ecourts-gov-in/list-court-complexes](list-court-complexes.md) to discover specific court locations.
- Data comes from India eCourts district court services and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/services-ecourts-gov-in/list-districts.json`](../../../catalog/models/services-ecourts-gov-in/list-districts.json) · Store page: https://www.sandbase.ai/model/services-ecourts-gov-in/list-districts
