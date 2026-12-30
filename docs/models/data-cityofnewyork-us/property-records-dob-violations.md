# NYC Open Data Property Records Dob Violations API: pricing, parameters and code examples

`data-cityofnewyork-us/property-records-dob-violations` · data API · NYC Open Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nyc-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cityofnewyork-us%2Fproperty-records-dob-violations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Open or resolved DOB violations, ECB/OATH summonses and outstanding penalties for a building by BIN.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cityofnewyork-us%2Fproperty-records-dob-violations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cityofnewyork-us%2Fproperty-records-dob-violations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cityofnewyork-us/property-records-dob-violations", "bin": "1015862"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cityofnewyork-us/property-records-dob-violations', {'bin': '1015862'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cityofnewyork-us/property-records-dob-violations", {
  "bin": "1015862"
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
	result, err := c.Run(ctx, "data-cityofnewyork-us/property-records-dob-violations", sandbase.Params{
		"bin": "1015862",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-cityofnewyork-us/property-records-dob-violations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `bin` | string | yes | 7-digit DOB Building Identification Number, e.g. `1015862` (first digit is the borough 1-5). Get it from `resolve_address`. Pattern: ^[1-5][0-9]{6}$.  |
| `kind` | string |  | dob: DOB Violations (3h2n-5cm9); ecb: ECB/OATH violations (6bgk-3dad).  |
| `limit` | number |  | Violations per page (1-100, default 25).  |
| `cursor` | string |  | Row offset to resume from: the `next_cursor` of the previous page. Pattern: ^[0-9]{1,9}$.  |

## Details

This API retrieves historical and active Department of Buildings (DOB) and Environmental Control Board (ECB/OATH) violations for a specific NYC property. It requires a 7-digit Building Identification Number (BIN) and accepts an optional violation kind and pagination parameters. Records are returned in descending order by issue date.

### Use cases

- Verify outstanding DOB boiler, elevator, or construction violations prior to a property transaction.
- Check for unpaid Environmental Control Board (ECB) penalties and hearing statuses on a specific building.
- Review the resolution history and inspector disposition comments for past property infractions.
- Track compliance and dismissal records for building equipment inspections.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cityofnewyork-us/property-records-dob-violations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"bin": "1015862"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bin` | string | Yes | 7-digit DOB Building Identification Number, e.g. `1015862` (first digit is the borough 1-5). Get it from `resolve_address`. Pattern: ^[1-5][0-9]{6}$. |
| `cursor` | string | No | Row offset to resume from: the `next_cursor` of the previous page. Pattern: ^[0-9]{1,9}$. |
| `kind` | string | No | dob: DOB Violations (3h2n-5cm9); ecb: ECB/OATH violations (6bgk-3dad). |
| `limit` | number | No | Violations per page (1-100, default 25). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bin": "1015862",
  "count": 25,
  "data_last_modified": "Sat, 26 Dec 2026 18:38:58 GMT",
  "dataset_id": "3h2n-5cm9",
  "kind": "dob",
  "limit": 25,
  "next_cursor": "25",
  "observed_at_ms": 1798441465260,
  "offset": 0,
  "source_urls": [
    "https://data.cityofnewyork.us/resource/3h2n-5cm9.json?bin=1015862&%24order=issue_date+DESC%2Cnumber&%24limit=25&%24offset=0"
  ],
  "violations": [
    {
      "amount_paid_usd": null,
      "balance_due_usd": null,
      "block": "00835",
      "category_or_status": "V*-DOB VIOLATION - DISMISSED",
      "certification_status": null,
      "description": "VIOLATION ISSUED-FAILURE TO FILE 2018 EXTERNAL HGH PRESSURE INSPECTION",
      "device_number": "00085337",
      "disposition_comments": "CIANOW CRM Violation Dismissed",
      "disposition_date": "2023-07-17",
      "fields": {
        "bin": "1015862",
        "block": "00835",
        "boro": "1",
        "description": "VIOLATION ISSUED-FAILURE TO FILE 2018 EXTERNAL HGH PRESSURE INSPECTION",
        "device_number": "00085337",
        "disposition_comments": "CIANOW CRM Violation Dismissed",
        "disposition_date": "20230717",
        "house_number": "350",
        "isn_dob_bis_viol": "2643183",
        "issue_date": "20230620",
        "lot": "00041",
        "number": "V*062023HBLVIO00817",
        "street": "5 AVENUE",
        "violation_category": "V*-DOB VIOLATION - DISMISSED",
        "violation_number": "00817",
        "violation_type": "HBLVIO-HIGH PRESSURE BOILER                                            BOILER  REQUIRED",
        "violation_type_code": "HBLVIO"
      },
      "hearing_date": null,
      "hearing_status": null,
      "house_number": "350",
      "infraction_codes": [],
      "isn": "2643183",
      "issue_date": "2023-06-20",
      "kind": "dob",
      "lot": "00041",
      "penalty_imposed_usd": null,
      "related_number": null,
      "respondent_name": null,
      "severity": null,
      "street": "5 AVENUE",
      "violation_number": "V*062023HBLVIO00817",
      "violation_type": "HBLVIO-HIGH PRESSURE BOILER                                            BOILER  REQUIRED",
      "violation_type_code": "HBLVIO"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `bin` | The 7-digit Building Identification Number assigned by the NYC Department of Buildings. |
| `kind` | The dataset source type, returning either 'dob' for standard inspector violations or 'ecb' for Environmental Control Board summonses. |
| `next_cursor` | The pagination offset value to pass into the cursor parameter of the next request. |
| `violations[].violation_number` | The official tracking identifier assigned to the violation or summons. |
| `violations[].issue_date` | The date the violation was issued, formatted as YYYY-MM-DD. |
| `violations[].category_or_status` | The current state or classification of the violation, such as dismissed or resolved. |
| `violations[].description` | A brief textual summary of the non-compliant condition or inspection failure. |
| `violations[].disposition_date` | The date the violation status was resolved or dismissed, formatted as YYYY-MM-DD. |
| `violations[].disposition_comments` | Official inspector or agency notes describing how the violation was resolved. |
| `violations[].fields` | An object containing the full, raw attribute key-value pairs from the source open data record. |

### Notes

- The 'bin' parameter must be a 7-digit string starting with borough digits 1 through 5; lookup a building's BIN using [property-records-resolve-address](property-records-resolve-address.md).
- Pagination is controlled using 'limit' (1 to 100, defaulting to 25) and 'cursor', which accepts the 'next_cursor' value from the previous page.
- If the requested BIN has no violations of the selected kind but exists in sibling datasets like [property-records-dob-permits](property-records-dob-permits.md), the response returns a successful empty page rather than a not-found error.
- Data comes from NYC Open Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cityofnewyork-us/property-records-dob-violations.json`](../../../catalog/models/data-cityofnewyork-us/property-records-dob-violations.json) · Store page: https://www.sandbase.ai/model/data-cityofnewyork-us/property-records-dob-violations
