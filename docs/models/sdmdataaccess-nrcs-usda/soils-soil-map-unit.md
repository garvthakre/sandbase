# USDA NRCS Soil Data Access Soils Soil Map Unit API: pricing, parameters and code examples

`sdmdataaccess-nrcs-usda/soils-soil-map-unit` · data API · USDA NRCS Soil Data Access · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/usda-nrcs-soil-data-access.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sdmdataaccess-nrcs-usda%2Fsoils-soil-map-unit#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Retrieve full soil properties and component soil series for a known SSURGO mukey.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sdmdataaccess-nrcs-usda%2Fsoils-soil-map-unit#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sdmdataaccess-nrcs-usda%2Fsoils-soil-map-unit#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sdmdataaccess-nrcs-usda/soils-soil-map-unit", "mukey": "523455"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sdmdataaccess-nrcs-usda/soils-soil-map-unit', {'mukey': '523455'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sdmdataaccess-nrcs-usda/soils-soil-map-unit", {
  "mukey": "523455"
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
	result, err := c.Run(ctx, "sdmdataaccess-nrcs-usda/soils-soil-map-unit", sandbase.Params{
		"mukey": "523455",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sdmdataaccess-nrcs-usda/soils-soil-map-unit` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `mukey` | string | yes | Numeric SSURGO map unit key (e.g. 523455). Pattern: ^[0-9]{1,12}$.  |

## Details

This API retrieves comprehensive SSURGO soil map unit attributes and constituent soil components using a numeric map unit key (mukey). It returns detailed map unit data such as farmland classification, drainage class, hydrologic group, and physical depth measurements alongside a breakdown of individual soil series components. A single valid numeric mukey string is required as input.

### Use cases

- Evaluate agricultural land quality and prime farmland eligibility for a specific parcel.
- Determine runoff potential and drainage characteristics for civil engineering or stormwater planning.
- Identify dominant soil series and taxonomic classifications within a targeted survey unit.
- Check for hydric soils or flood and ponding frequencies to support environmental impact assessments.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sdmdataaccess-nrcs-usda/soils-soil-map-unit" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"mukey": "523455"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `mukey` | string | Yes | Numeric SSURGO map unit key (e.g. 523455). Pattern: ^[0-9]{1,12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "acres": 7210,
  "area_name": "Williamson County, Tennessee",
  "areasymbol": "TN187",
  "bedrock_depth_cm": null,
  "capability_class": "2",
  "components": [
    {
      "cokey": "28194148",
      "drainage_class": "Well drained",
      "elevation_m": 206,
      "geomorphic_desc": "stream terraces on basins",
      "hydrologic_group": "B",
      "major_component": true,
      "name": "Armour",
      "pct": 90,
      "slope_pct": 4,
      "taxonomic_class": "Fine-silty, mixed, active, thermic Ultic Hapludalfs",
      "taxonomic_order": "Alfisols"
    }
  ],
  "drainage_class": "Well drained",
  "farmland_class": "All areas are prime farmland",
  "flooding_frequency": "None",
  "hydric_pct": 0,
  "hydrologic_group": "B",
  "kind": "Consociation",
  "mukey": "523455",
  "musym": "ArB",
  "name": "Armour silt loam, 2 to 5 percent slopes",
  "ponding_frequency_pct": 0,
  "water_table_depth_cm": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `mukey` | The unique numeric identifier for the SSURGO map unit as a string. |
| `name` | The full descriptive name of the soil map unit, including slope range. |
| `acres` | Total land area encompassed by this map unit, measured in acres. |
| `farmland_class` | Agricultural designation indicating whether the soil meets prime farmland criteria. |
| `drainage_class` | Natural drainage classification describing water movement through the map unit. |
| `hydrologic_group` | Hydrologic soil group letter code indicating runoff potential. |
| `components[].name` | Soil series name of the constituent component. |
| `components[].pct` | Percentage of the map unit area represented by this individual component. |
| `components[].taxonomic_class` | Full USDA soil taxonomy classification string for the component. |
| `water_table_depth_cm` | Minimum depth to the seasonal high water table in centimeters, or null if not present. |

### Notes

- The 'mukey' parameter must be a numeric string containing between 1 and 12 digits.
- Depth fields such as 'bedrock_depth_cm' and 'water_table_depth_cm' return null when no restrictive layer or water table is documented within observation limits.
- To look up or filter map units across broader geographic extents, use [sdmdataaccess-nrcs-usda/soils-soil-map-units](soils-soil-map-units.md) or inspect survey metadata via [sdmdataaccess-nrcs-usda/survey-areas-soil-survey-area](survey-areas-soil-survey-area.md).
- Data comes from USDA NRCS Soil Data Access and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sdmdataaccess-nrcs-usda/soils-soil-map-unit.json`](../../../catalog/models/sdmdataaccess-nrcs-usda/soils-soil-map-unit.json) · Store page: https://www.sandbase.ai/model/sdmdataaccess-nrcs-usda/soils-soil-map-unit
