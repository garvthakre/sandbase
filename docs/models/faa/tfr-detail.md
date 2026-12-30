# FAA public records Tfr Detail API: pricing, parameters and code examples

`faa/tfr-detail` · data API · FAA public records · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/faa-public-records.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=faa%2Ftfr-detail#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull FAA Temporary Flight Restriction details by NOTAM ID. Retrieve full text, effective times, controlling facilities, altitudes, and polygon coordinates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=faa%2Ftfr-detail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=faa%2Ftfr-detail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "faa/tfr-detail", "notam_id": "6/6924"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('faa/tfr-detail', {'notam_id': '6/6924'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("faa/tfr-detail", {
  "notam_id": "6/6924"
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
	result, err := c.Run(ctx, "faa/tfr-detail", sandbase.Params{
		"notam_id": "6/6924",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/faa/tfr-detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `notam_id` | string | yes | FDC NOTAM number, e.g. 6/6924 (also FDC 6/6924, 6_6924, or a tfr.faa.gov detail URL).  |

## Details

This API retrieves detailed information for an active FAA Temporary Flight Restriction (TFR) by its NOTAM number. It returns the regulatory authority, controlling facility, effective times, full text, and geometric boundaries including altitude ceilings, floors, and polygon coordinates. Input can be passed as an FDC NOTAM identifier or a direct tfr.faa.gov detail URL.

### Use cases

- Plot airspace restriction polygons and circles on interactive aviation or flight-planning maps.
- Verify whether a planned flight path intersects altitude floors and ceilings of an active security or space operations TFR.
- Display the complete verbatim FDC NOTAM text and controlling ARTCC facility for pilot briefings.
- Monitor active launch hazard areas for spaceflight operations using coordinates and activation schedules.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/faa/tfr-detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"notam_id": "6/6924"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `notam_id` | string | Yes | FDC NOTAM number, e.g. 6/6924 (also FDC 6/6924, 6_6924, or a tfr.faa.gov detail URL). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "areas": [
    {
      "ceiling": {
        "feet": 3000,
        "reference": "AGL",
        "unit": "FT",
        "value": 3000
      },
      "circle": {
        "center": {
          "latitude": 28.4125,
          "longitude": -81.57222222
        },
        "radius_nm": 3
      },
      "floor": {
        "feet": 0,
        "reference": "AGL",
        "unit": "FT",
        "value": 0
      },
      "name": "Area A",
      "polygon": [
        [
          -81.57222222
        ]
      ],
      "schedules": []
    }
  ],
  "cfr_section": "99.7",
  "city": "DISNEY WORLD THEME PARK, ORLANDO",
  "detail_url": "https://tfr.faa.gov/tfr3/?page=detail_6_6924",
  "effective_end": null,
  "effective_start": null,
  "facility": "ZJX",
  "issued_at": "2026-11-10T17:43:43Z",
  "local_time_zone": "UTC",
  "name": "2026 Disney World",
  "notam_id": "6/6924",
  "observed_at_ms": 1798441146498,
  "purpose": null,
  "source_url": "https://tfr.faa.gov/download/detail_6_6924.xml",
  "state": "FLORIDA",
  "text": "!FDC 6/6924 ZJX FL..AIRSPACE DISNEY WORLD THEME PARK, ORLANDO, FL..TEMPORARY FLIGHT RESTRICTIONS. THIS NOTAM REPLACES NOTAM 4/3634 TO REFLECT UPDATED LANGUAG...",
  "type": "SECURITY"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `notam_id` | The FDC NOTAM identifier for the temporary flight restriction. |
| `cfr_section` | The Code of Federal Regulations section establishing the legal authority for the restriction, such as 99.7 or 91.143. |
| `effective_end` | The ISO 8601 UTC timestamp when the restriction expires, or null if it remains in effect until further notice. |
| `text` | The raw, full text of the FDC NOTAM as published by the FAA. |
| `areas[].floor.feet` | The lower altitude boundary of the restricted airspace area in feet relative to the reference datum. |
| `areas[].ceiling.feet` | The upper altitude boundary of the restricted airspace area in feet relative to the reference datum. |
| `areas[].circle.center` | The latitude and longitude coordinates in decimal degrees for the center point of a circular restriction zone. |
| `areas[].circle.radius_nm` | The radius of a circular restricted area expressed in nautical miles. |
| `areas[].polygon` | An array of coordinate pairs representing [longitude, latitude] points that outline the restricted boundary. |

### Notes

- Valid NOTAM identifiers can be discovered by first querying [faa/tfr-list](tfr-list.md).
- The `notam_id` parameter accepts multiple standard formats, such as `6/6924`, `FDC 6/6924`, `6_6924`, or complete tfr.faa.gov detail URLs.
- Expired, canceled, or invalid TFRs are purged from the source system and will return a `not_found` error.
- Data comes from FAA public records and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/faa/tfr-detail.json`](../../../catalog/models/faa/tfr-detail.json) · Store page: https://www.sandbase.ai/model/faa/tfr-detail
