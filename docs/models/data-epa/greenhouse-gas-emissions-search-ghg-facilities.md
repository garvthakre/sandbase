# EPA Envirofacts Greenhouse Gas Emissions Search Ghg Facilities API: pricing, parameters and code examples

`data-epa/greenhouse-gas-emissions-search-ghg-facilities` · data API · EPA Envirofacts · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/epa-envirofacts.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-epa%2Fgreenhouse-gas-emissions-search-ghg-facilities#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find a company's or an area's large greenhouse gas emitters and suppliers with their GHGRP ids: "Cleveland-Cliffs facilities reporting greenhouse gases in 2023", "auto plants in Ohio in the GHGRP".

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-epa%2Fgreenhouse-gas-emissions-search-ghg-facilities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-epa%2Fgreenhouse-gas-emissions-search-ghg-facilities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-epa/greenhouse-gas-emissions-search-ghg-facilities", "parent_company": "KRATON CORP"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-epa/greenhouse-gas-emissions-search-ghg-facilities', {'parent_company': 'KRATON CORP'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-epa/greenhouse-gas-emissions-search-ghg-facilities", {
  "parent_company": "KRATON CORP"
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
	result, err := c.Run(ctx, "data-epa/greenhouse-gas-emissions-search-ghg-facilities", sandbase.Params{
		"parent_company": "KRATON CORP",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-epa/greenhouse-gas-emissions-search-ghg-facilities` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | ZIP code, or its first 3 or 4 digits. Pattern: ^[0-9]{3,5}$.  |
| `city` | string |  | Words of the city name, matched in order.  |
| `name` | string |  | Words of the facility name.  |
| `year` | number |  | Reporting year; defaults to the newest year EPA has published.  |
| `limit` | number |  | Results per page, 1 to 100.  |
| `naics` | string |  | NAICS code or prefix the facility reported (3361 motor vehicles, 331110 steel mills). Pattern: ^[0-9]{2,6}$.  |
| `state` | string |  | Two-letter code of a state, DC or territory (PR, GU, VI, AS, MP). Pattern: ^[A-Za-z]{2}$.  |
| `county` | string |  | Words of the county name, matched in order ("harris").  |
| `offset` | number |  | Results to skip; pass the previous page's `next_offset`.  |
| `parent_company` | string |  | Words of a parent company name ("cleveland-cliffs").  |

## Details

This endpoint searches facilities reporting to the EPA Greenhouse Gas Reporting Program (GHGRP) for a given reporting year. Searches require at least one filter, such as facility name, parent company, state, county, city, ZIP prefix, or NAICS code prefix. It returns facility identifiers, physical locations, parent company ownership shares, and reported 40 CFR Part 98 subparts.

### Use cases

- Locate all active direct emitters and suppliers owned by a specific corporate parent.
- Find major industrial greenhouse gas reporting facilities within a specific county or ZIP code prefix.
- Identify facilities operating under a specific NAICS industry sector code, such as chemical manufacturing or steel mills.
- Retrieve GHGRP facility IDs to query detailed emission volumes using the greenhouse gas emissions endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-epa/greenhouse-gas-emissions-search-ghg-facilities" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"parent_company": "KRATON CORP"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city` | string | No | Words of the city name, matched in order. |
| `county` | string | No | Words of the county name, matched in order ("harris"). |
| `limit` | number | No | Results per page, 1 to 100. |
| `naics` | string | No | NAICS code or prefix the facility reported (3361 motor vehicles, 331110 steel mills). Pattern: ^[0-9]{2,6}$. |
| `name` | string | No | Words of the facility name. |
| `offset` | number | No | Results to skip; pass the previous page's `next_offset`. |
| `parent_company` | string | No | Words of a parent company name ("cleveland-cliffs"). |
| `state` | string | No | Two-letter code of a state, DC or territory (PR, GU, VI, AS, MP). Pattern: ^[A-Za-z]{2}$. |
| `year` | number | No | Reporting year; defaults to the newest year EPA has published. |
| `zip` | string | No | ZIP code, or its first 3 or 4 digits. Pattern: ^[0-9]{3,5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "next_offset": null,
  "results": [
    {
      "address": "2 EVERITT AVE., S. END",
      "city": "PANAMA CITY",
      "county": "BAY COUNTY",
      "facility_types": "Direct Emitter",
      "frs_registry_id": "110071161743",
      "ghg_facility_id": 1002442,
      "latitude": 30.1676,
      "longitude": -85.62089,
      "naics_code": "325211",
      "name": "KRATON CHEMICAL",
      "parent_companies": [
        {
          "name": "KRATON CORP",
          "share_percent": 100
        }
      ],
      "parent_company": "KRATON CORP (100%)",
      "reported_subparts": [
        "C"
      ],
      "state": "FL",
      "year": 2023,
      "zip": "32401"
    }
  ],
  "year": 2023
}
```

### Response fields

| Field | Meaning |
|---|---|
| `year` | The greenhouse gas reporting year queried, matching the requested year or defaulting to the most recent published year. |
| `next_offset` | The integer offset to pass into the next page request, or null if there are no further records. |
| `results[].ghg_facility_id` | The unique numerical identifier assigned to the facility under the EPA Greenhouse Gas Reporting Program. |
| `results[].frs_registry_id` | The 12-digit Facility Registry Service identifier used to cross-reference the site across other EPA programs. |
| `results[].name` | The reported operational name of the facility. |
| `results[].naics_code` | The 6-digit North American Industry Classification System code reported by the facility. |
| `results[].facility_types` | The classification of the reporter under the program, such as Direct Emitter or Supplier. |
| `results[].parent_companies[].name` | The legal name of a parent company holding an ownership stake in the facility. |
| `results[].parent_companies[].share_percent` | The percentage of facility ownership held by the parent company, from 0 to 100. |
| `results[].reported_subparts[]` | The 40 CFR Part 98 regulatory subpart codes the facility reported under (such as 'C' for general stationary fuel combustion). |

### Notes

- At least one search filter (such as `parent_company`, `name`, `state`, or `naics`) is required; text filters match terms in order.
- Paging is handled via `limit` (1 to 100, default 25) and `offset`; pass `next_offset` from the response to fetch the next page.
- Use the returned `ghg_facility_id` with [data-epa/greenhouse-gas-emissions-ghg-emissions](greenhouse-gas-emissions-ghg-emissions.md) to inspect reported gas quantities, or link `frs_registry_id` to [data-epa/facility-registry-frs-facility](facility-registry-frs-facility.md).
- Data comes from EPA Envirofacts and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-epa/greenhouse-gas-emissions-search-ghg-facilities.json`](../../../catalog/models/data-epa/greenhouse-gas-emissions-search-ghg-facilities.json) · Store page: https://www.sandbase.ai/model/data-epa/greenhouse-gas-emissions-search-ghg-facilities
