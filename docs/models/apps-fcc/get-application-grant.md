# FCC Equipment Authorization Application Grant Details API: pricing, parameters and code examples

`apps-fcc/get-application-grant` · data API · FCC Equipment Authorization · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fcc-equipment-authorization.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=apps-fcc%2Fget-application-grant#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_authorizations or lookup_fcc_id, with a row's application_id and fcc_id, for the authorized technical parameters and conditions of a grant.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=apps-fcc%2Fget-application-grant#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=apps-fcc%2Fget-application-grant#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "apps-fcc/get-application-grant", "application_id": "q1dhN6Wq1ePi3QQOGoeGRQ==", "fcc_id": "IPH-10A154"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('apps-fcc/get-application-grant', {'application_id': 'q1dhN6Wq1ePi3QQOGoeGRQ==', 'fcc_id': 'IPH-10A154'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("apps-fcc/get-application-grant", {
  "application_id": "q1dhN6Wq1ePi3QQOGoeGRQ==",
  "fcc_id": "IPH-10A154"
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
	result, err := c.Run(ctx, "apps-fcc/get-application-grant", sandbase.Params{
		"application_id": "q1dhN6Wq1ePi3QQOGoeGRQ==",
		"fcc_id": "IPH-10A154",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/apps-fcc/get-application-grant` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `fcc_id` | string | yes | FCC ID: grantee code (3 characters, or 5 when it starts with 2) followed by the product code, hyphen included when the ID has one, e.g. IPH-10A154, BCG-E9187A, 2AAMI-XYZ1.  |
| `application_id` | string | yes | Opaque base64 filing token as printed in search results (e.g. q1dhN6Wq1ePi3QQOGoeGRQ==); a percent-encoded copy from a URL is accepted.  |

## Details

This API retrieves the Form 731 Grant of Equipment Authorization for an individual FCC filing. It returns grantee details, authorization dates, operational conditions, and technical parameters such as frequency bands, output power, and rule parts. Requests require a valid FCC ID and the filing's base64 application identifier.

### Use cases

- Verifying the authorized radio frequency bands and maximum conducted output power for a certified device.
- Auditing mandatory grant conditions, such as required RF exposure antenna separation distances.
- Checking whether an approved transmitter is classified as a modular component or standalone equipment.
- Extracting official authorization dates and grantee contact information for hardware compliance records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/apps-fcc/get-application-grant" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"application_id": "q1dhN6Wq1ePi3QQOGoeGRQ==", "fcc_id": "IPH-10A154"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `application_id` | string | Yes | Opaque base64 filing token as printed in search results (e.g. q1dhN6Wq1ePi3QQOGoeGRQ==); a percent-encoded copy from a URL is accepted. |
| `fcc_id` | string | Yes | FCC ID: grantee code (3 characters, or 5 when it starts with 2) followed by the product code, hyphen included when the ID has one, e.g. IPH-10A154, BCG-E9187A, 2AAMI-XYZ1. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "application_dated": "2026-03-27",
  "application_id": "q1dhN6Wq1ePi3QQOGoeGRQ==",
  "attention": "Ben Karsak , Manager, Compliance Engineering",
  "conditions": [
    "Output Power listed is the maximum conducted output power. The antenna(s) used for this transmitter must be installed and operated so as to provide a separat..."
  ],
  "date_of_grant": "2026-03-27",
  "ea_number": "EA267740",
  "equipment_class": "Digital Transmission System",
  "fcc_id": "IPH-10A154",
  "grantee_address_lines": [
    "Garmin International Inc"
  ],
  "grantee_name": "Garmin International Inc",
  "modular_type": "Does not apply",
  "notes": "Digital Transceiver",
  "observed_at_ms": 1798437080201,
  "rule_parts": [
    {
      "emission_designator": null,
      "frequency_tolerance": null,
      "grant_notes": null,
      "lower_frequency_mhz": 2402,
      "output_watts": 0.0004,
      "rule_part": "15C",
      "upper_frequency_mhz": 2480
    }
  ],
  "source_url": "https://apps.fcc.gov/oetcf/eas/reports/Eas731GrantForm.cfm?mode=COPY&RequestTimeout=500&application_id=q1dhN6Wq1ePi3QQOGoeGRQ%3D%3D&fcc_id=IPH-10A154"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `date_of_grant` | The date the equipment authorization grant was officially issued, formatted as YYYY-MM-DD. |
| `equipment_class` | The FCC equipment classification name designating the hardware category. |
| `modular_type` | The modular approval status of the device, indicating if it is a modular transmitter or if modular approval does not apply. |
| `conditions[]` | Text statements detailing operational constraints, maximum power definitions, and RF exposure requirements. |
| `rule_parts[].rule_part` | The specific FCC rule part under which the transmission parameters are authorized, such as 15C. |
| `rule_parts[].lower_frequency_mhz` | The lower bound of the authorized frequency range in megahertz. |
| `rule_parts[].upper_frequency_mhz` | The upper bound of the authorized frequency range in megahertz. |
| `rule_parts[].output_watts` | The maximum authorized transmitter output power measured in watts. |

### Notes

- Obtain the required `application_id` and `fcc_id` parameters using [apps-fcc/lookup-fcc-id](lookup-fcc-id.md) or [apps-fcc/search-authorizations](search-authorizations.md).
- The `application_id` parameter accepts both standard base64 strings and percent-encoded string representations.
- If the upstream FCC database cannot resolve the provided `application_id`, the API returns an HTTP 503 error mapped to a not found status.
- To download test reports, schematics, and user manuals associated with the filing, call [apps-fcc/get-application-exhibits](get-application-exhibits.md).
- Data comes from FCC Equipment Authorization and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/apps-fcc/get-application-grant.json`](../../../catalog/models/apps-fcc/get-application-grant.json) · Store page: https://www.sandbase.ai/model/apps-fcc/get-application-grant
