# FMCSA SAFER and SMS carrier registry Get Carrier Snapshot API: pricing, parameters and code examples

`safer-fmcsa-dot/get-carrier-snapshot` · data API · FMCSA SAFER and SMS carrier registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fmcsa-safer-and-sms-carrier-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=safer-fmcsa-dot%2Fget-carrier-snapshot#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a USDOT or MC/MX number (from search_carriers, search_sms_carriers or elsewhere) and need the carrier's registration, fleet and safety summary.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=safer-fmcsa-dot%2Fget-carrier-snapshot#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=safer-fmcsa-dot%2Fget-carrier-snapshot#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "safer-fmcsa-dot/get-carrier-snapshot", "usdot_number": "53467"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('safer-fmcsa-dot/get-carrier-snapshot', {'usdot_number': '53467'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("safer-fmcsa-dot/get-carrier-snapshot", {
  "usdot_number": "53467"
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
	result, err := c.Run(ctx, "safer-fmcsa-dot/get-carrier-snapshot", sandbase.Params{
		"usdot_number": "53467",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/safer-fmcsa-dot/get-carrier-snapshot` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `mc_mx_number` | string |  | MC or MX docket number, digits with an optional MC-/MX- prefix (`MC-138328` or `138328`). One of usdot_number or mc_mx_number.  |
| `usdot_number` | string |  | USDOT number (digits), or a SAFER query.asp / SMS /SMS/Carrier/{dot}/ URL. One of usdot_number or mc_mx_number.  |

## Details

This API retrieves a carrier's official FMCSA SAFER Company Snapshot record, including registration status, fleet size, driver counts, operating authority, and safety ratings. It requires either a numeric USDOT number (or SAFER/SMS URL) or an MC/MX docket number.

### Use cases

- Verify active operating authority and USDOT registration status before dispatching freight to a carrier.
- Check fleet scale by inspecting reported power units, driver counts, and annual vehicle miles traveled.
- Evaluate safety performance metrics using 24-month crash counts and vehicle or driver out-of-service percentages.
- Confirm physical addresses, legal names, and DBA names against insurance and compliance documentation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/safer-fmcsa-dot/get-carrier-snapshot" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"usdot_number": "53467"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `mc_mx_number` | string | No | MC or MX docket number, digits with an optional MC-/MX- prefix (`MC-138328` or `138328`). One of usdot_number or mc_mx_number. |
| `usdot_number` | string | No | USDOT number (digits), or a SAFER query.asp / SMS /SMS/Carrier/{dot}/ URL. One of usdot_number or mc_mx_number. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "authorized_for": [
    "Broker of Property (Except Household Goods)"
  ],
  "canada_crashes": {
    "as_of": "2026-12-26",
    "fatal": 0,
    "injury": 0,
    "total": 0,
    "tow": 0
  },
  "canada_inspections": {
    "as_of": "2026-12-26",
    "inspections": {
      "driver": 3,
      "vehicle": 1
    },
    "out_of_service": {
      "driver": 0,
      "vehicle": 0
    },
    "out_of_service_pct": {
      "driver": 0,
      "vehicle": 0
    },
    "total": 3
  },
  "cargo_carried": [
    "General Freight"
  ],
  "carrier_operation": [
    "Interstate"
  ],
  "data_as_of": "2026-12-26",
  "data_notes": [
    "Carrier Registration Information Outdated"
  ],
  "dba_name": null,
  "docket_numbers": [
    "MC-138328"
  ],
  "drivers": 9107,
  "duns_number": "22-086-565",
  "entity_type": "CARRIER/BROKER",
  "legal_name": "WERNER ENTERPRISES INC",
  "licensing_url": "https://motus.dot.gov/customer/53467/account",
  "mailing_address": "PO BOX 45308, OMAHA, NE 68145-0308",
  "mailing_address_lines": [
    "PO BOX 45308"
  ],
  "mcs150_form_date": "2024-07-23",
  "mcs150_mileage": {
    "miles": 796071597,
    "year": 2023
  },
  "non_cmv_units": 0,
  "observed_at_ms": 1798442251878,
  "operating_authority_status": "AUTHORIZED FOR",
  "operation_classification": [
    "Auth. For Hire"
  ],
  "out_of_service_date": null,
  "phone": "(402) 895-6640",
  "physical_address": "14507 FRONTIER ROAD, OMAHA, NE 68138",
  "physical_address_lines": [
    "14507 FRONTIER ROAD"
  ],
  "power_units": 9863,
  "requested": {
    "param": "USDOT",
    "value": "53467"
  },
  "safety_rating": {
    "as_of": "2026-12-26",
    "rating": "Satisfactory",
    "rating_date": "1995-08-08",
    "review_date": "2024-11-15",
    "type": "Non-Ratable"
  },
  "sms_url": "https://ai.fmcsa.dot.gov/SMS/Carrier/53467/Overview.aspx",
  "source_url": "https://safer.fmcsa.dot.gov/query.asp?searchtype=ANY&query_type=queryCarrierSnapshot&query_param=USDOT&query_string=53467",
  "state_carrier_id": null,
  "us_crashes": {
    "as_of": "2026-12-26",
    "fatal": 10,
    "injury": 238,
    "total": 685,
    "tow": 437
  },
  "us_inspections": {
    "as_of": "2026-12-26",
    "inspections": {
      "driver": 12286,
      "hazmat": 356,
      "iep": 0,
      "vehicle": 6717
    },
    "national_average_as_of": "2026-11-27",
    "national_average_pct": {
      "driver": 6.67,
      "hazmat": 4.44,
      "iep": null,
      "vehicle": 22.26
    },
    "out_of_service": {
      "driver": 118,
      "hazmat": 8,
      "iep": 0,
      "vehicle": 1335
    },
    "out_of_service_pct": {
      "driver": 1,
      "hazmat": 2.2,
      "iep": 0,
      "vehicle": 19.9
    },
    "total": 12296,
    "total_iep": 0
  },
  "usdot_number": "53467",
  "usdot_status": "ACTIVE"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `usdot_status` | Current registration status of the carrier's USDOT number, such as 'ACTIVE'. |
| `operating_authority_status` | Operating authority status with the FMCSA, such as 'AUTHORIZED FOR'. |
| `authorized_for[]` | Specific authority types granted to the entity, such as motor carrier or broker of property. |
| `power_units` | Total number of commercial power units reported by the carrier. |
| `drivers` | Total number of drivers operating vehicles for the carrier. |
| `safety_rating.rating` | Federal safety rating assigned to the carrier, such as 'Satisfactory'. |
| `us_inspections.out_of_service_pct.vehicle` | Percentage of US vehicle inspections that resulted in an out-of-service order over the past 24 months. |
| `us_crashes.total` | Total number of US reportable crashes over the trailing 24-month period. |
| `mcs150_mileage.miles` | Vehicle miles traveled reported on the carrier's MCS-150 form for the indicated calendar year. |
| `data_notes[]` | System warning flags or status annotations, such as notices for outdated registration or mileage data. |

### Notes

- You must provide exactly one lookup identifier: either `usdot_number` or `mc_mx_number`.
- The `usdot_number` parameter accepts raw digit strings as well as full URLs from SAFER (`query.asp`) or SMS (`/SMS/Carrier/{dot}/`).
- If you do not have a carrier's USDOT or MC number, locate it first using [safer-fmcsa-dot/search-carriers](search-carriers.md).
- Data comes from FMCSA SAFER and SMS carrier registry and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/safer-fmcsa-dot/get-carrier-snapshot.json`](../../../catalog/models/safer-fmcsa-dot/get-carrier-snapshot.json) · Store page: https://www.sandbase.ai/model/safer-fmcsa-dot/get-carrier-snapshot
