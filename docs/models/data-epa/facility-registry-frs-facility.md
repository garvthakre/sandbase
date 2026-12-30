# EPA Envirofacts Facility Registry Frs Facility API: pricing, parameters and code examples

`data-epa/facility-registry-frs-facility` · data API · EPA Envirofacts · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/epa-envirofacts.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-epa%2Ffacility-registry-frs-facility#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To cross-walk one plant between EPA programs: from a TRI facility id to its GHGRP facility id or back, from a registry id to everything EPA tracks at the site, or to read a plant's industry codes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-epa%2Ffacility-registry-frs-facility#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-epa%2Ffacility-registry-frs-facility#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-epa/facility-registry-frs-facility", "registry_id": "110030900997"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-epa/facility-registry-frs-facility', {'registry_id': '110030900997'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-epa/facility-registry-frs-facility", {
  "registry_id": "110030900997"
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
	result, err := c.Run(ctx, "data-epa/facility-registry-frs-facility", sandbase.Params{
		"registry_id": "110030900997",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-epa/facility-registry-frs-facility` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `program` | string |  | Program acronym: TRIS (TRI), E-GGRT (GHGRP), ICIS, RCRAINFO, NPDES, EIS or a state system. Pattern: ^[A-Za-z0-9-]{1,20}$.  |
| `program_id` | string |  | The facility's id in `program`. Pattern: ^[A-Za-z0-9 -]{1,40}$.  |
| `registry_id` | string |  | FRS registry id, such as 110030900997. Pass this, or `program` with `program_id`. Pattern: ^[0-9]{12}$.  |

## Details

This API retrieves details for a single facility from the EPA Facility Registry Service (FRS), including location attributes, industry classifications, and linked environmental program IDs. It accepts either a 12-digit FRS registry ID or a program acronym paired with a program-specific facility ID. The response cross-references identifiers across programs such as TRI, GHGRP, RCRAInfo, and ICIS.

### Use cases

- Map a Toxics Release Inventory (TRI) facility ID to its corresponding Greenhouse Gas Reporting Program (GHGRP) facility ID.
- Look up an FRS registry ID to correlate compliance records found in EPA ECHO datasets.
- Retrieve all primary and secondary NAICS or SIC industry codes assigned to a plant across different state and federal programs.
- Identify all regulatory program permits and reporting IDs tied to a single physical location.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-epa/facility-registry-frs-facility" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"registry_id": "110030900997"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `program` | string | No | Program acronym: TRIS (TRI), E-GGRT (GHGRP), ICIS, RCRAINFO, NPDES, EIS or a state system. Pattern: ^[A-Za-z0-9-]{1,20}$. |
| `program_id` | string | No | The facility's id in `program`. Pattern: ^[A-Za-z0-9 -]{1,40}$. |
| `registry_id` | string | No | FRS registry id, such as 110030900997. Pass this, or `program` with `program_id`. Pattern: ^[0-9]{12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "2419 STATE ROUTE 618",
  "city": "BELPRE",
  "country": "USA",
  "county": "WASHINGTON",
  "county_fips": "39167",
  "epa_region": 5,
  "ghg_facility_ids": [
    1000032
  ],
  "latitude": 39.281072,
  "longitude": -81.637901,
  "matched_program": null,
  "naics": [
    {
      "code": "325211",
      "description": "PLASTICS MATERIAL AND RESIN MANUFACTURING",
      "primary": "unknown",
      "program": "TRIS",
      "program_id": "45714SHLLC2982W"
    }
  ],
  "name": "KRATON POLYMERS U.S. LLC",
  "programs": [
    {
      "address": "2419 STATE ROUTE 618",
      "city": "BELPRE",
      "name": "KRATON CORPORATION",
      "program": "AIR",
      "program_id": "OH0000000684010011",
      "state": "OH",
      "zip": "457140235"
    }
  ],
  "registry_id": "110030900997",
  "sic": [
    {
      "code": "2822",
      "description": "SYNTHETIC RUBBER (VULCANIZABLE ELASTOMERS)",
      "primary": "primary",
      "program": "AIR",
      "program_id": "OH0000000684010011"
    }
  ],
  "site_type": "STATIONARY",
  "state": "OH",
  "supplemental_location": null,
  "tri_facility_ids": [
    "45714SHLLC2982W"
  ],
  "zip": "45714"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `registry_id` | The 12-digit unique identifier assigned to the facility in the EPA Facility Registry Service. |
| `name` | The primary reported business or operating name of the facility in the FRS registry. |
| `county_fips` | The 5-digit Federal Information Processing Standard (FIPS) county code for the facility's location. |
| `latitude` | The facility's geographic latitude coordinate in decimal degrees. |
| `longitude` | The facility's geographic longitude coordinate in decimal degrees. |
| `ghg_facility_ids[]` | List of numeric Greenhouse Gas Reporting Program (GHGRP/E-GGRT) facility IDs linked to this site. |
| `tri_facility_ids[]` | List of alphanumeric Toxics Release Inventory (TRI/TRIS) facility IDs linked to this site. |
| `programs[].program` | The acronym of the EPA or state environmental regulatory program (such as AIR, BR, or ICIS) tracking the facility. |
| `programs[].program_id` | The identifier assigned to the facility within that specific regulatory program. |
| `naics[].code` | The 6-digit North American Industry Classification System (NAICS) industry code reported under a specific program. |

### Notes

- You must provide either `registry_id` (a 12-digit string) or both `program` and `program_id`.
- Program acronyms containing slashes (such as `AIRS/AFS`) are not supported in the query input; look up those records using `registry_id` instead.
- If a queried program ID is associated with multiple registry entries, the API returns the first matched registry record.
- Extracted IDs can be used directly in related endpoints like [data-epa/toxic-releases-tri-releases](toxic-releases-tri-releases.md) or [data-epa/greenhouse-gas-emissions-ghg-emissions](greenhouse-gas-emissions-ghg-emissions.md).
- Data comes from EPA Envirofacts and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-epa/facility-registry-frs-facility.json`](../../../catalog/models/data-epa/facility-registry-frs-facility.json) · Store page: https://www.sandbase.ai/model/data-epa/facility-registry-frs-facility
