# FMCSA SAFER and SMS carrier registry Get Sms Overview API: pricing, parameters and code examples

`safer-fmcsa-dot/get-sms-overview` · data API · FMCSA SAFER and SMS carrier registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fmcsa-safer-and-sms-carrier-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=safer-fmcsa-dot%2Fget-sms-overview#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a USDOT number and need the SMS safety performance view (BASICs, investigations, inspection and crash breakdown) rather than SAFER's registration snapshot.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=safer-fmcsa-dot%2Fget-sms-overview#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=safer-fmcsa-dot%2Fget-sms-overview#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "safer-fmcsa-dot/get-sms-overview", "usdot_number": "53467"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('safer-fmcsa-dot/get-sms-overview', {'usdot_number': '53467'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("safer-fmcsa-dot/get-sms-overview", {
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
	result, err := c.Run(ctx, "safer-fmcsa-dot/get-sms-overview", sandbase.Params{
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

Same call via the path form: `POST /v1/api/safer-fmcsa-dot/get-sms-overview` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `usdot_number` | string | yes | USDOT number (digits) or an SMS /SMS/Carrier/{dot}/ URL.  |

## Details

This API retrieves safety performance overview data for a commercial motor carrier from the FMCSA Safety Measurement System (SMS). It accepts a USDOT number or full SMS carrier URL and returns crash statistics, inspection breakdowns, BASIC category status, and recent investigation records. Use this endpoint when evaluating carrier safety metrics rather than general registration data.

### Use cases

- Screening motor carriers for high out-of-service inspection rates before onboarding them to a freight network.
- Monitoring crash frequency categorized by towaway, injury, and fatal incidents over a 24-month rolling period.
- Checking the public visibility and detail URLs for a carrier's seven SMS BASIC safety categories.
- Auditing a carrier's past regulatory investigations and active enforcement penalty notices.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/safer-fmcsa-dot/get-sms-overview" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"usdot_number": "53467"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `usdot_number` | string | Yes | USDOT number (digits) or an SMS /SMS/Carrier/{dot}/ URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "activities_as_of": "2026-11-27",
  "address": "14507 FRONTIER ROAD, OMAHA, NE 68138",
  "address_lines": [
    "14507 FRONTIER ROAD"
  ],
  "basics": [
    {
      "key": "UnsafeDriving",
      "name": "Unsafe Driving",
      "public": true,
      "url": "https://ai.fmcsa.dot.gov/SMS/Carrier/53467/BASIC/UnsafeDriving.aspx"
    }
  ],
  "complete_profile_url": "https://ai.fmcsa.dot.gov/SMS/Carrier/53467/CompleteProfile.aspx",
  "crash_summary": {
    "fatal_crashes": {
      "count": 9
    },
    "injury_crashes": {
      "count": 234
    },
    "towaway_crashes": {
      "count": 456
    }
  },
  "download_url": "https://ai.fmcsa.dot.gov/SMS/Carrier/53467/Download.aspx?BASIC=0&FileType=XML",
  "drivers": 9107,
  "enforcement_cases": "No penalties found",
  "enforcement_cases_as_of": "2026-12-27",
  "inspection_summary": {
    "driver_inspections": {
      "count": 12025,
      "out_of_service_pct": 0.9
    },
    "pct_placardable_hm_inspections": {
      "pct": 1.8
    },
    "placardable_hm_inspections": {
      "count": 121,
      "out_of_service_pct": 5.8
    },
    "vehicle_inspections": {
      "count": 6554,
      "out_of_service_pct": 19.8
    }
  },
  "inspections": 12035,
  "inspections_with_violations": 3780,
  "inspections_without_violations": 8255,
  "investigations": [
    {
      "date": "2015-02-25",
      "date_text": "2/25/2015",
      "type": "Non-Ratable Review"
    }
  ],
  "legal_name": "WERNER ENTERPRISES INC",
  "most_recent_investigation": {
    "date": "2015-02-25",
    "date_text": "2/25/2015",
    "type": "Non-Ratable Review"
  },
  "observed_at_ms": 1798437112973,
  "record_end_date": "2026-11-27",
  "registration_flags": [],
  "snapshot_url": "https://safer.fmcsa.dot.gov/query.asp?searchtype=ANY&query_type=queryCarrierSnapshot&query_param=USDOT&query_string=53467",
  "source_url": "https://ai.fmcsa.dot.gov/SMS/Carrier/53467/Overview.aspx",
  "total_crashes": 699,
  "total_inspections": 12035,
  "usdot_number": "53467",
  "vehicles": 9851
}
```

### Response fields

| Field | Meaning |
|---|---|
| `usdot_number` | The numeric USDOT identifier assigned to the motor carrier. |
| `legal_name` | The registered legal business name of the carrier. |
| `basics[]` | List of the seven SMS Behavior Analysis and Safety Improvement Categories (BASICs) with their display names, public visibility status, and detail URLs. |
| `crash_summary` | Object containing counts of fatal, injury, and towaway crashes reported over the 24-month record period. |
| `inspection_summary.driver_inspections.out_of_service_pct` | Percentage of driver-focused safety inspections that resulted in an out-of-service violation order. |
| `inspection_summary.vehicle_inspections.out_of_service_pct` | Percentage of vehicle safety inspections that resulted in an out-of-service violation order. |
| `inspections_with_violations` | Total count of inspections where at least one safety or compliance violation was cited. |
| `investigations[]` | Array of recent safety investigations containing the review date and investigation type. |
| `enforcement_cases` | Summary text indicating whether active enforcement penalties or cases were found against the carrier. |
| `record_end_date` | The closing date in YYYY-MM-DD format for the 24-month activity window summarized in the response. |

### Notes

- The `usdot_number` parameter accepts either numeric digits or a complete FMCSA SMS overview URL (such as `https://ai.fmcsa.dot.gov/SMS/Carrier/{dot}/Overview.aspx`).
- To retrieve the baseline company snapshot and authority status rather than safety performance, use [safer-fmcsa-dot/get-carrier-snapshot](get-carrier-snapshot.md).
- For detailed violation records and raw safety metrics beyond the summary view, use [safer-fmcsa-dot/get-sms-safety-records](get-sms-safety-records.md).
- Data comes from FMCSA SAFER and SMS carrier registry and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/safer-fmcsa-dot/get-sms-overview.json`](../../../catalog/models/safer-fmcsa-dot/get-sms-overview.json) · Store page: https://www.sandbase.ai/model/safer-fmcsa-dot/get-sms-overview
