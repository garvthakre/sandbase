# FMCSA SAFER and SMS carrier registry Get Sms Safety Records API: pricing, parameters and code examples

`safer-fmcsa-dot/get-sms-safety-records` · data API · FMCSA SAFER and SMS carrier registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fmcsa-safer-and-sms-carrier-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=safer-fmcsa-dot%2Fget-sms-safety-records#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need the individual inspections, violations or crashes behind a carrier's SMS totals.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=safer-fmcsa-dot%2Fget-sms-safety-records#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=safer-fmcsa-dot%2Fget-sms-safety-records#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "safer-fmcsa-dot/get-sms-safety-records", "usdot_number": "53467"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('safer-fmcsa-dot/get-sms-safety-records', {'usdot_number': '53467'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("safer-fmcsa-dot/get-sms-safety-records", {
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
	result, err := c.Run(ctx, "safer-fmcsa-dot/get-sms-safety-records", sandbase.Params{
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

Same call via the path form: `POST /v1/api/safer-fmcsa-dot/get-sms-safety-records` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `basic` | string |  | Restrict the export to one BASIC (the site's Download focus). Default all. crash_indicator exports crashes only.  |
| `continuation` | string |  | Opaque cursor from a previous call's meta.page.next_cursor (the record offset); omit for the first page.  |
| `usdot_number` | string | yes | USDOT number (digits) or an SMS /SMS/Carrier/{dot}/ URL.  |

## Details

This endpoint returns the detailed safety records for a motor carrier from the FMCSA Safety Measurement System (SMS) over a 24-month period. It breaks down individual roadside inspections, recorded violations, involved vehicles, crashes, and serious violations. To retrieve records, provide a valid USDOT number and optionally filter by a specific Behavior Analysis and Safety Improvement Category (BASIC).

### Use cases

- Audit a carrier's historical roadside inspection reports and violation patterns before onboarding.
- Inspect individual vehicle VINs and license plates involved in past safety incidents.
- Review crash reports and serious violation logs behind a carrier's aggregate safety percentiles.
- Track citation histories and out-of-service violations assigned to specific driver or vehicle units.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/safer-fmcsa-dot/get-sms-safety-records" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"usdot_number": "53467"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `basic` | string | No | Restrict the export to one BASIC (the site's Download focus). Default all. crash_indicator exports crashes only. |
| `continuation` | string | No | Opaque cursor from a previous call's meta.page.next_cursor (the record offset); omit for the first page. |
| `usdot_number` | string | Yes | USDOT number (digits) or an SMS /SMS/Carrier/{dot}/ URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "basic": {
    "code": 0,
    "name": "All"
  },
  "count": 50,
  "crashes": [],
  "inspections": [
    {
      "hazmat_inspection": false,
      "inspection_date": "2026-06-26",
      "level": 3,
      "placardable_hazmat_vehicle_inspection": false,
      "report_number": "AR5430001097",
      "report_state": "AR",
      "time_weight": 3,
      "vehicles": [
        {
          "license_number": "W40840",
          "license_state": "NE",
          "unit": 1,
          "unit_type": "Truck Tractor",
          "vin": "3HSDZAPR2RN275835"
        }
      ],
      "violations": [
        {
          "basic": "Unsafe Driving",
          "code": "392.2-SLLLR",
          "convicted_of_different_charge": false,
          "description": "State/Local Laws - Lane restriction violation",
          "out_of_service": false,
          "time_severity_weight": 3,
          "unit": "D"
        }
      ]
    }
  ],
  "observed_at_ms": 1798437117324,
  "offset": 0,
  "page_size": 50,
  "serious_violations": [],
  "snapshot_date": "2026-11-27",
  "source_url": "https://ai.fmcsa.dot.gov/SMS/Carrier/53467/Download.aspx?BASIC=0&FileType=XML",
  "total_crashes": 701,
  "total_inspections": 12035,
  "total_records": 12736,
  "total_serious_violations": 0,
  "usdot_number": "53467"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_records` | The total count of all records combined across inspections, crashes, and serious violations for the 24-month window. |
| `snapshot_date` | The effective date of the FMCSA SMS monthly data snapshot in YYYY-MM-DD format. |
| `inspections[].report_number` | The unique state-assigned identifier for the roadside inspection report. |
| `inspections[].inspection_date` | The date the roadside inspection was performed in YYYY-MM-DD format. |
| `inspections[].time_weight` | The FMCSA time weight multiplier applied to the inspection, ranging from 1 to 3 based on recency. |
| `inspections[].vehicles[].vin` | The vehicle identification number (VIN) for the unit involved in the inspection. |
| `inspections[].violations[].code` | The specific federal or state regulation section cited for the violation. |
| `inspections[].violations[].out_of_service` | Indicates whether the cited violation resulted in an immediate out-of-service order. |
| `total_crashes` | The total number of DOT-reportable crashes on the carrier's record over the 24-month timeframe. |

### Notes

- Results return up to 50 records per response; retrieve subsequent batches by passing the continuation cursor from the prior response.
- Records are ordered sequentially through inspections, followed by crashes, and finally serious violations.
- Filter by a single category such as 'crash_indicator' or specific BASICs using the 'basic' parameter, or retrieve higher-level metric percentiles via [safer-fmcsa-dot/get-sms-overview](get-sms-overview.md).
- Data comes from FMCSA SAFER and SMS carrier registry and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/safer-fmcsa-dot/get-sms-safety-records.json`](../../../catalog/models/safer-fmcsa-dot/get-sms-safety-records.json) · Store page: https://www.sandbase.ai/model/safer-fmcsa-dot/get-sms-safety-records
