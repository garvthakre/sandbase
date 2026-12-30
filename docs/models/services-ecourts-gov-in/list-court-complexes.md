# India eCourts district court services List Court Complexes API: pricing, parameters and code examples

`services-ecourts-gov-in/list-court-complexes` · data API · India eCourts district court services · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/india-ecourts-district-court-services.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=services-ecourts-gov-in%2Flist-court-complexes#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have state_code and dist_code and need a court_complex_code for list_establishments or to scope a case.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=services-ecourts-gov-in%2Flist-court-complexes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=services-ecourts-gov-in%2Flist-court-complexes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "services-ecourts-gov-in/list-court-complexes", "dist_code": "7", "state_code": "26"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('services-ecourts-gov-in/list-court-complexes', {'dist_code': '7', 'state_code': '26'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("services-ecourts-gov-in/list-court-complexes", {
  "dist_code": "7",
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
	result, err := c.Run(ctx, "services-ecourts-gov-in/list-court-complexes", sandbase.Params{
		"dist_code": "7",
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

Same call via the path form: `POST /v1/api/services-ecourts-gov-in/list-court-complexes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dist_code` | string | yes | District code from list_districts. Pattern: ^[0-9]{1,4}$.  |
| `state_code` | string | yes | Pattern: ^[0-9]{1,3}$.  |

## Details

Returns the court complexes located within a specific district, along with their associated establishment codes. It requires a numeric state code and district code, which can be retrieved from preceding location endpoints.

### Use cases

- Find valid court complex codes within a district to query court establishments.
- Resolve a human-readable court complex name to its specific internal identifier.
- Narrow down the geographical search scope when searching for district court cases.
- Map multiple court establishment codes to their overarching court complex.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/services-ecourts-gov-in/list-court-complexes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dist_code": "7", "state_code": "26"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dist_code` | string | Yes | District code from list_districts. Pattern: ^[0-9]{1,4}$. |
| `state_code` | string | Yes | Pattern: ^[0-9]{1,3}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "complexes": [
    {
      "court_complex_code": "1260007",
      "differ_mast_est": "Y",
      "establishment_codes": [
        "1"
      ],
      "name": "Patiala House Court Complex",
      "raw_value": "1260007@1,2,3,4@Y"
    }
  ],
  "dist_code": "7",
  "observed_at_ms": 1798473548204,
  "source_url": "https://services.ecourts.gov.in/ecourtindia_v6/?p=casestatus/index",
  "state_code": "26"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `complexes[]` | List of court complexes operating under the requested district. |
| `complexes[].court_complex_code` | Unique numeric string identifier for the court complex used in subsequent lookups. |
| `complexes[].name` | The plain-text legal or public name of the court complex. |
| `complexes[].establishment_codes[]` | List of individual court establishment code strings grouped under this complex. |
| `complexes[].differ_mast_est` | Single-character flag indicating whether the complex has different master establishments ('Y' or 'N'). |
| `complexes[].raw_value` | The unparsed string from the source portal containing the complex code, establishment list, and flag separated by '@'. |
| `dist_code` | The district code passed in the request as a string. |
| `state_code` | The state code passed in the request as a string. |
| `observed_at_ms` | Epoch timestamp in milliseconds representing when the response data was captured. |
| `source_url` | URL of the eCourts service portal where this data was queried. |

### Notes

- Both `state_code` (1 to 3 digits) and `dist_code` (1 to 4 digits) must be numeric strings obtained from [services-ecourts-gov-in/list-districts](list-districts.md).
- Use the returned `court_complex_code` to query individual court branches via [services-ecourts-gov-in/list-establishments](list-establishments.md).
- Responses do not support pagination; all complexes matching the given district are returned in a single list.
- Data comes from India eCourts district court services and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/services-ecourts-gov-in/list-court-complexes.json`](../../../catalog/models/services-ecourts-gov-in/list-court-complexes.json) · Store page: https://www.sandbase.ai/model/services-ecourts-gov-in/list-court-complexes
