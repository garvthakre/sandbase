# India eCourts district court services List Establishments API: pricing, parameters and code examples

`services-ecourts-gov-in/list-establishments` · data API · India eCourts district court services · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/india-ecourts-district-court-services.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=services-ecourts-gov-in%2Flist-establishments#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have state_code, dist_code and court_complex_code and need the establishments in the complex.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=services-ecourts-gov-in%2Flist-establishments#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=services-ecourts-gov-in%2Flist-establishments#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "services-ecourts-gov-in/list-establishments", "court_complex_code": "1260007", "dist_code": "7", "state_code": "26"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('services-ecourts-gov-in/list-establishments', {'court_complex_code': '1260007', 'dist_code': '7', 'state_code': '26'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("services-ecourts-gov-in/list-establishments", {
  "court_complex_code": "1260007",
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
	result, err := c.Run(ctx, "services-ecourts-gov-in/list-establishments", sandbase.Params{
		"court_complex_code": "1260007",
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

Same call via the path form: `POST /v1/api/services-ecourts-gov-in/list-establishments` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dist_code` | string | yes | Pattern: ^[0-9]{1,4}$.  |
| `state_code` | string | yes | Pattern: ^[0-9]{1,3}$.  |
| `court_complex_code` | string | yes | Bare complex code from list_court_complexes (e.g. 1260007); the raw `a@b@c` value is accepted and reduced to its first segment.  |

## Details

This API returns the list of court establishments functioning within a specified Indian district court complex. It requires a state_code, dist_code, and court_complex_code as inputs. Each returned entry provides the establishment's unique identification code and full official title.

### Use cases

- Populate establishment dropdowns in legal workflow and case-tracking applications.
- Identify specific court benches, such as the Principal District Judge or Chief Metropolitan Magistrate, within a complex.
- Resolve valid establishment codes (est_code) needed for subsequent case searches.
- Build a directory of court establishments categorized by district and complex.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/services-ecourts-gov-in/list-establishments" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"court_complex_code": "1260007", "dist_code": "7", "state_code": "26"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `court_complex_code` | string | Yes | Bare complex code from list_court_complexes (e.g. 1260007); the raw `a@b@c` value is accepted and reduced to its first segment. |
| `dist_code` | string | Yes | Pattern: ^[0-9]{1,4}$. |
| `state_code` | string | Yes | Pattern: ^[0-9]{1,3}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "court_complex_code": "1260007",
  "dist_code": "7",
  "establishments": [
    {
      "est_code": "1",
      "name": "District and Sessions Judge,New Delhi, PHC"
    }
  ],
  "observed_at_ms": 1798476786721,
  "source_url": "https://services.ecourts.gov.in/ecourtindia_v6/?p=casestatus/index",
  "state_code": "26"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `court_complex_code` | The unique code identifying the court complex. |
| `dist_code` | The numeric identifier for the district as a string. |
| `state_code` | The numeric identifier for the state as a string. |
| `establishments[]` | A list of court establishments operating inside the specified court complex. |
| `establishments[].est_code` | The identifier code assigned to the court establishment. |
| `establishments[].name` | The official designation and name of the court establishment. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the establishment data was observed. |
| `source_url` | The eCourts services portal URL from which the data was retrieved. |

### Notes

- You can retrieve valid complex codes using [services-ecourts-gov-in/list-court-complexes](list-court-complexes.md).
- The court_complex_code parameter accepts either a standard code or a compound format like a@b@c, which is automatically reduced to its first token.
- The dist_code parameter requires a numeric string of 1 to 4 digits, while state_code requires a numeric string of 1 to 3 digits.
- Data comes from India eCourts district court services and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/services-ecourts-gov-in/list-establishments.json`](../../../catalog/models/services-ecourts-gov-in/list-establishments.json) · Store page: https://www.sandbase.ai/model/services-ecourts-gov-in/list-establishments
