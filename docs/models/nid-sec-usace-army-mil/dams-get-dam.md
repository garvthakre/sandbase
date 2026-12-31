# USACE National Inventory of Dams Detailed Profile API: pricing, parameters and code examples

`nid-sec-usace-army-mil/dams-get-dam` · data API · USACE National Inventory of Dams · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/usace-national-inventory-of-dams.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nid-sec-usace-army-mil%2Fdams-get-dam#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get engineering, operational, and safety records for a dam using its federal_id. Inspect structural dimensions, reservoir volumes, and hazard risks.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nid-sec-usace-army-mil%2Fdams-get-dam#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nid-sec-usace-army-mil%2Fdams-get-dam#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nid-sec-usace-army-mil/dams-get-dam", "federal_id": "NV10122"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nid-sec-usace-army-mil/dams-get-dam', {'federal_id': 'NV10122'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nid-sec-usace-army-mil/dams-get-dam", {
  "federal_id": "NV10122"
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
	result, err := c.Run(ctx, "nid-sec-usace-army-mil/dams-get-dam", sandbase.Params{
		"federal_id": "NV10122",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nid-sec-usace-army-mil/dams-get-dam` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `federal_id` | string | yes | USACE National Inventory of Dams Federal ID (e.g. NV10122 for Hoover Dam). Pattern: ^[A-Za-z0-9]{4,16}$.  |

## Details

This API retrieves detailed engineering, geographic, operational, and safety records for a single dam. It requires the dam's National Inventory of Dams (NID) identifier provided via the federal_id parameter.

### Use cases

- Evaluate downstream hazard risks and emergency preparedness by inspecting hazard classifications and Emergency Action Plan status.
- Retrieve water volume limits and reservoir surface dimensions for regional hydrological modeling.
- Verify dam structural dimensions, such as height, crest length, and construction material, for engineering assessments.
- Audit regulatory compliance by reviewing recent inspection dates, responsible agencies, and condition assessment reports.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nid-sec-usace-army-mil/dams-get-dam" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"federal_id": "NV10122"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `federal_id` | string | Yes | USACE National Inventory of Dams Federal ID (e.g. NV10122 for Hoover Dam). Pattern: ^[A-Za-z0-9]{4,16}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "city": "Laughlin",
  "condition_assessment": "Not Available",
  "congressional_district": "Congressional District 01, Nevada",
  "county": "Clark",
  "dam_length_ft": 1244,
  "data_last_updated": "12/8/2026",
  "drainage_area_sq_miles": 167800,
  "eap_prepared": "Yes",
  "federal_id": "NV10122",
  "hazard_potential": "High",
  "last_inspection_date": "2/9/2023",
  "latitude": 36.0163,
  "longitude": -114.7374,
  "max_storage_acre_ft": 30237000,
  "name": "Hoover Dam",
  "nid_height_ft": 730,
  "nid_id": "NV10122",
  "nid_storage_acre_ft": 30237000,
  "normal_storage_acre_ft": 28255000,
  "operational_status": null,
  "other_names": "Lake Mead",
  "owner_names": "BUREAU OF RECLAMATION",
  "primary_dam_type": "Concrete",
  "primary_owner_type": "Federal",
  "primary_purpose": "Hydroelectric",
  "purposes": "Hydroelectric;Irrigation;Water Supply",
  "river_or_stream": "Colorado River",
  "source_agency": "Bureau of Reclamation",
  "state": "Nevada",
  "surface_area_acres": 162700,
  "website_url": "https://www.usbr.gov/ssle/damsafety/",
  "year_completed": 1935
}
```

### Response fields

| Field | Meaning |
|---|---|
| `federal_id` | Unique alphanumeric National Inventory of Dams identifier assigned to the structure. |
| `hazard_potential` | Downstream hazard risk rating associated with dam failure or misoperation, such as High. |
| `nid_height_ft` | Structural height of the dam measured from the lowest point of the foundation to the crest, in feet. |
| `dam_length_ft` | Total crest length of the dam structure, in feet. |
| `max_storage_acre_ft` | Maximum reservoir volume capacity at top-of-dam elevation, measured in acre-feet. |
| `drainage_area_sq_miles` | Total watershed area contributing runoff upstream of the dam, measured in square miles. |
| `eap_prepared` | Status indicating whether an Emergency Action Plan has been prepared for the dam. |
| `last_inspection_date` | Date of the most recent safety inspection, formatted as M/D/YYYY. |

### Notes

- The federal_id must be an alphanumeric string between 4 and 16 characters in length (for example, NV10122).
- Dates such as last_inspection_date and data_last_updated are returned as strings formatted as M/D/YYYY.
- To locate valid federal IDs by name or location, use [nid-sec-usace-army-mil/dams-suggest-dams](dams-suggest-dams.md) or [nid-sec-usace-army-mil/dams-list-dams](dams-list-dams.md).
- Data comes from USACE National Inventory of Dams and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nid-sec-usace-army-mil/dams-get-dam.json`](../../../catalog/models/nid-sec-usace-army-mil/dams-get-dam.json) · Store page: https://www.sandbase.ai/model/nid-sec-usace-army-mil/dams-get-dam
