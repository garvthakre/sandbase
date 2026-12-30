# FAA public records Aircraft API: pricing, parameters and code examples

`faa/aircraft` · data API · FAA public records · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/faa-public-records.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=faa%2Faircraft#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up who owns a US-registered aircraft or what a tail number is.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=faa%2Faircraft#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=faa%2Faircraft#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "faa/aircraft", "n_number": "N637JB"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('faa/aircraft', {'n_number': 'N637JB'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("faa/aircraft", {
  "n_number": "N637JB"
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
	result, err := c.Run(ctx, "faa/aircraft", sandbase.Params{
		"n_number": "N637JB",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/faa/aircraft` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `n_number` | string | yes | US registration (tail number) with or without the N prefix, e.g. N637JB or 637jb.  |

## Details

This API retrieves official FAA registry records for a single US-registered aircraft, including ownership details, airframe specifications, and airworthiness certificates. It requires an `n_number` parameter, which accepts a standard tail number with or without the leading 'N'.

### Use cases

- Verify the registered owner identity and mailing address for a US aircraft.
- Retrieve airframe specifications such as serial number, manufacturer, and year of manufacture during pre-purchase due diligence.
- Look up hexadecimal Mode S codes to correlate aircraft identities with ADS-B tracking feeds.
- Check registration validity, expiration dates, and airworthiness certificate classifications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/faa/aircraft" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"n_number": "N637JB"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `n_number` | string | Yes | US registration (tail number) with or without the N prefix, e.g. N637JB or 637jb. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "airworthiness": {
    "airworthiness_date": "2006-05-24",
    "category": "Transport",
    "classification": "Standard",
    "engine_manufacturer": "IAE",
    "engine_model": "V2527-A5",
    "exception_code": "No",
    "type_certificate_data_sheet": "A28NM",
    "type_certificate_holder": "AIRBUS SAS"
  },
  "description": {
    "aircraft_type": "Fixed Wing Multi-Engine",
    "certificate_issue_date": "2006-05-24",
    "date_change_authorized": null,
    "dealer": "No",
    "engine_type": "Turbo-fan",
    "expiration_date": "2030-05-31",
    "fractional_owner": "NO",
    "manufacture_year": "2006",
    "manufacturer": "AIRBUS",
    "mode_s_code_hex": "A85887",
    "mode_s_code_octal": "52054207",
    "model": "A320-232",
    "pending_number_change": null,
    "registration_type": "Corporation",
    "serial_number": "2781",
    "status": "Valid"
  },
  "fuel_modifications": [],
  "multiple_records": false,
  "n_number": "N637JB",
  "observed_at_ms": 1798441141894,
  "other_owner_names": [],
  "owner": {
    "city": "LONG ISLAND CITY",
    "country": "UNITED STATES",
    "county": "QUEENS",
    "name": "JETBLUE AIRWAYS CORP",
    "state": "NEW YORK",
    "street": "27-01 QUEENS PLAZA NORTH",
    "street2": null,
    "zip_code": "11101-4020"
  },
  "reservation": null,
  "source_url": "https://registry.faa.gov/AircraftInquiry/Search/NNumberResult?nNumberTxt=N637JB",
  "status": "assigned",
  "status_text": "N637JB is Assigned",
  "temporary_certificates": [
    {
      "Certificate Number": "T063945",
      "Expiration Date": "06/23/2006",
      "Issue Date": "05/24/2006"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `status` | Current assignment status of the N-number (e.g., 'assigned'). |
| `description.manufacturer` | Name of the aircraft manufacturer. |
| `description.model` | Manufacturer model designation of the aircraft. |
| `description.serial_number` | Manufacturer-assigned serial number for the airframe. |
| `description.mode_s_code_hex` | Mode S transponder address formatted as a hexadecimal string. |
| `description.expiration_date` | Date when the current aircraft registration expires, formatted as YYYY-MM-DD. |
| `owner.name` | Full legal name of the registered owner or operating corporation. |
| `airworthiness.airworthiness_date` | Date the airworthiness certificate was issued, formatted as YYYY-MM-DD. |

### Notes

- The `n_number` parameter is case-insensitive and can be submitted with or without the 'N' prefix (for example, 'N637JB' or '637jb').
- Deregistered tail numbers return only registration status details rather than complete aircraft and owner records, while unassigned numbers return a not found response.
- To check if an unused tail number can be reserved, see [faa/n-number-availability](n-number-availability.md), or access registration records directly using [faa/aircraft-documents](aircraft-documents.md).
- Data comes from FAA public records and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/faa/aircraft.json`](../../../catalog/models/faa/aircraft.json) · Store page: https://www.sandbase.ai/model/faa/aircraft
