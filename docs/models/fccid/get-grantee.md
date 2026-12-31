# FCCID.io RF Hardware Registry Grantee Products API: pricing, parameters and code examples

`fccid/get-grantee` · data API · FCCID.io RF Hardware Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fccid-io-rf-hardware-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fccid%2Fget-grantee#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Listing hardware products filed by a specific manufacturer's FCC grantee code.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fccid%2Fget-grantee#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fccid%2Fget-grantee#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fccid/get-grantee", "grantee_code": "BCG"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fccid/get-grantee', {'grantee_code': 'BCG'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fccid/get-grantee", {
  "grantee_code": "BCG"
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
	result, err := c.Run(ctx, "fccid/get-grantee", sandbase.Params{
		"grantee_code": "BCG",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fccid/get-grantee` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum applications to return (default 20).  |
| `query` | string |  | Optional filter on FCC ID or application description.  |
| `grantee_code` | string | yes | 3 to 5 character FCC grantee code (e.g. BCG, A3L).  |

## Details

This API retrieves company registration details and filed FCC ID applications associated with an FCC grantee code. It requires a 3- to 5-character grantee code and accepts optional parameters to limit the result count or filter filings by keyword or ID.

### Use cases

- Cataloging all radio-frequency hardware devices certified by a specific electronics manufacturer.
- Verifying the registered legal entity name and mailing address assigned to an FCC grantee code.
- Auditing the historical filing timeline and certification volume for a competitor's hardware portfolio.
- Searching an equipment vendor's catalog to identify specific device categories such as handhelds or Bluetooth peripherals.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fccid/get-grantee" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"grantee_code": "BCG"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `grantee_code` | string | Yes | 3 to 5 character FCC grantee code (e.g. BCG, A3L). |
| `limit` | number | No | Maximum applications to return (default 20). |
| `query` | string | No | Optional filter on FCC ID or application description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "applications": [
    {
      "application_date": "2003-09-16",
      "description": "Bluetooth MouseOriginal Equipment",
      "fcc_id": "BCG1938",
      "url": "https://fccid.io/BCG1938"
    }
  ],
  "city": "Cupertino",
  "company": "Apple Inc.",
  "country": "United States",
  "grantee_code": "BCG",
  "mailing_address": "One Apple Park Way",
  "matched": 100,
  "returned": 20,
  "state": "California",
  "total_applications": 100,
  "url": "https://fccid.io/BCG"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `company` | Legal name of the entity registered under the grantee code. |
| `grantee_code` | The 3- to 5-character identifier assigned by the FCC to the manufacturer. |
| `mailing_address` | Street address on file with the FCC for the grantee organization. |
| `total_applications` | Total number of FCC ID applications on record for this grantee. |
| `applications[].fcc_id` | Full FCC identifier string assigned to the registered hardware device. |
| `applications[].application_date` | Date the application was submitted or granted, in YYYY-MM-DD format. |
| `applications[].description` | Equipment classification and device description text submitted with the filing. |
| `applications[].url` | Direct URL to the filing's detail page on FCCID.io. |

### Notes

- The `grantee_code` parameter accepts 3- to 5-character alphanumeric codes (such as 'BCG' for Apple or 'A3L' for Samsung).
- Responses return a maximum of 20 application records by default, which can be adjusted using the `limit` parameter.
- Use the `query` parameter to filter the `applications` array by matching text in the description or FCC ID.
- For detailed test reports, schematics, and frequency bands of an individual filing found in `applications[].fcc_id`, use [fccid/get-fcc-id](get-fcc-id.md).
- Data comes from FCCID.io RF Hardware Registry and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fccid/get-grantee.json`](../../../catalog/models/fccid/get-grantee.json) · Store page: https://www.sandbase.ai/model/fccid/get-grantee
