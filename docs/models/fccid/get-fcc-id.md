# FCCID.io RF Hardware Registry Device Specifications API: pricing, parameters and code examples

`fccid/get-fcc-id` · data API · FCCID.io RF Hardware Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fccid-io-rf-hardware-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fccid%2Fget-fcc-id#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Inspecting hardware specifications, model numbers, and RF frequency bands for a known FCC ID.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fccid%2Fget-fcc-id#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fccid%2Fget-fcc-id#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fccid/get-fcc-id", "fcc_id": "BCG-E8430A"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fccid/get-fcc-id', {'fcc_id': 'BCG-E8430A'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fccid/get-fcc-id", {
  "fcc_id": "BCG-E8430A"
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
	result, err := c.Run(ctx, "fccid/get-fcc-id", sandbase.Params{
		"fcc_id": "BCG-E8430A",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fccid/get-fcc-id` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full fccid.io device URL.  |
| `fcc_id` | string |  | FCC ID (e.g. BCG-E8430A).  |

## Details

This API retrieves equipment authorization details and radio frequency (RF) grants for a specific FCC filing. It returns device metadata including manufacturer, model numbers, certification dates, and authorized frequency ranges. Requests accept either an FCC identifier string or a direct fccid.io URL.

### Use cases

- Verify the authorized RF operating frequencies and power rules for an imported wireless device.
- Map an FCC ID found on physical hardware to its retail device name and associated model numbers.
- Audit equipment authorization history to check for recent Class II permissive changes or modifications.
- Identify the registered manufacturer and grantee entity behind a certified electronic component.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fccid/get-fcc-id" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"fcc_id": "BCG-E8430A"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `fcc_id` | string | No | FCC ID (e.g. BCG-E8430A). |
| `url` | string | No | Full fccid.io device URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "certification_date": "2023-09-12",
  "device_name": "iPhone 15",
  "fcc_id": "BCG-E8430A",
  "grantee_code": "BCG",
  "grants": [
    {
      "application_purpose": "Class II permissive change or modification of presently authorized equipment",
      "final_action_date": "2024-12-17",
      "frequency_range": "3750-3930 MHz"
    }
  ],
  "manufacturer": "Apple Inc.",
  "model_number": "A2846, A3089, A3090, A3092",
  "product_code": "E8430A",
  "title": "FCC ID BCG-E8430A - SMARTPHONE",
  "url": "https://fccid.io/BCG-E8430A"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `fcc_id` | The full FCC identifier composed of the grantee code and product code. |
| `device_name` | The trade or marketing name of the certified hardware. |
| `manufacturer` | The legal name of the manufacturing company or applicant entity. |
| `model_number` | A comma-separated string listing all hardware model numbers covered by the grant. |
| `certification_date` | The original approval date of the equipment authorization, formatted as YYYY-MM-DD. |
| `grants[]` | A list of individual RF authorization records associated with this filing. |
| `grants[].frequency_range` | The authorized RF transmission spectrum range, expressed in MHz. |
| `grants[].application_purpose` | The administrative type of the grant, such as 'Original Equipment' or a permissive change. |
| `grants[].final_action_date` | The date the specific frequency grant was authorized or updated, formatted as YYYY-MM-DD. |

### Notes

- Requests accept either an `fcc_id` string (e.g., `BCG-E8430A`) or a complete fccid.io device `url`.
- Dates are consistently formatted as YYYY-MM-DD.
- To look up the registered entity details for a code prefix, use [fccid/get-grantee](get-grantee.md).
- To find equipment authorized within specific radio bands, query [fccid/search-by-frequency](search-by-frequency.md).
- Data comes from FCCID.io RF Hardware Registry and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fccid/get-fcc-id.json`](../../../catalog/models/fccid/get-fcc-id.json) · Store page: https://www.sandbase.ai/model/fccid/get-fcc-id
