# EPA Envirofacts Greenhouse Gas Emissions Ghg Emissions API: pricing, parameters and code examples

`data-epa/greenhouse-gas-emissions-ghg-emissions` · data API · EPA Envirofacts · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/epa-envirofacts.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-epa%2Fgreenhouse-gas-emissions-ghg-emissions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For a facility's greenhouse gas emissions over time: "Kraton Belpre's CO2e emissions from 2015 to 2023", "how much methane did the Lima refinery emit in 2023".

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-epa%2Fgreenhouse-gas-emissions-ghg-emissions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-epa%2Fgreenhouse-gas-emissions-ghg-emissions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-epa/greenhouse-gas-emissions-ghg-emissions", "ghg_facility_id": 1000032}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-epa/greenhouse-gas-emissions-ghg-emissions', {'ghg_facility_id': 1000032})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-epa/greenhouse-gas-emissions-ghg-emissions", {
  "ghg_facility_id": 1000032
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
	result, err := c.Run(ctx, "data-epa/greenhouse-gas-emissions-ghg-emissions", sandbase.Params{
		"ghg_facility_id": 1000032,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-epa/greenhouse-gas-emissions-ghg-emissions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year_to` | number |  | Last reporting year.  |
| `year_from` | number |  | First reporting year.  |
| `ghg_facility_id` | number | yes | GHGRP facility id, such as 1000032.  |

## Details

This API returns historical greenhouse gas emissions data and profile information for a specific facility registered with the EPA Greenhouse Gas Reporting Program (GHGRP). Results include annual totals, emissions broken down by individual gas, and sector categories, ordered newest to oldest. Requests require a numeric GHGRP facility ID, with optional filters for a start and end reporting year.

### Use cases

- Track historical carbon dioxide equivalent emissions for a specific manufacturing plant across multiple years.
- Examine annual methane and nitrous oxide emissions breakdown for an industrial refinery.
- Inspect parent company ownership percentages alongside reported emissions data.
- Check whether a facility has discontinued reporting or remains an active direct emitter.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-epa/greenhouse-gas-emissions-ghg-emissions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ghg_facility_id": 1000032}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ghg_facility_id` | number | Yes | GHGRP facility id, such as 1000032. |
| `year_from` | number | No | First reporting year. |
| `year_to` | number | No | Last reporting year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "facility": {
    "address": "2419 State Route 618",
    "city": "BELPRE",
    "county": "WASHINGTON COUNTY",
    "facility_types": "Direct Emitter",
    "frs_registry_id": "110030900997",
    "ghg_facility_id": 1000032,
    "latitude": 39.281072,
    "longitude": -81.637901,
    "naics_code": "325212",
    "name": "KRATON Corporation",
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
    "state": "OH",
    "year": 2023,
    "zip": "45714"
  },
  "unit": "metric tons CO2e",
  "years": [
    {
      "biogenic_co2": null,
      "gases": [
        {
          "co2e": 209273.1,
          "gas": "CO2",
          "name": "Carbon Dioxide"
        }
      ],
      "reported_subparts": [
        "C"
      ],
      "reporting_status": null,
      "sectors": [
        {
          "co2e": 209507.268,
          "sector": "Other",
          "subsector": "Manufacturing",
          "type": "emissions"
        }
      ],
      "supplied_co2e": null,
      "total_co2e": 209507.268,
      "year": 2023
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `facility.ghg_facility_id` | Unique numeric identifier assigned to the facility by the EPA Greenhouse Gas Reporting Program. |
| `facility.frs_registry_id` | EPA Facility Registry Service identification number for cross-referencing other federal environmental records. |
| `facility.parent_companies[].share_percent` | Percentage of ownership interest held by the specified parent company. |
| `unit` | Standard reporting unit applied to all emissions values, typically metric tons CO2e. |
| `years[].year` | Four-digit calendar reporting year. |
| `years[].total_co2e` | Total direct facility emissions in metric tons CO2e, excluding biogenic carbon dioxide. |
| `years[].gases[].gas` | Chemical formula of the reported greenhouse gas, such as CO2, CH4, or N2O. |
| `years[].gases[].co2e` | Quantity of the specific gas emitted, converted to metric tons CO2e. |
| `years[].sectors[].subsector` | EPA industry subsector classification assigned to the emissions source. |

### Notes

- Facility IDs can be discovered using [data-epa/greenhouse-gas-emissions-search-ghg-facilities](greenhouse-gas-emissions-search-ghg-facilities.md) or matched via [data-epa/facility-registry-frs-facility](facility-registry-frs-facility.md).
- Results in the years list are sorted descending by reporting year.
- If a facility halted operations or met EPA exclusion criteria for a reporting year, total_co2e will be null and reporting_status will reflect the reason.
- Requests with an unrecognized ghg_facility_id return a not_found error.
- Data comes from EPA Envirofacts and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-epa/greenhouse-gas-emissions-ghg-emissions.json`](../../../catalog/models/data-epa/greenhouse-gas-emissions-ghg-emissions.json) · Store page: https://www.sandbase.ai/model/data-epa/greenhouse-gas-emissions-ghg-emissions
