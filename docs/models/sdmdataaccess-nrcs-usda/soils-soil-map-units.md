# USDA NRCS Soil Data Access Soils Soil Map Units API: pricing, parameters and code examples

`sdmdataaccess-nrcs-usda/soils-soil-map-units` · data API · USDA NRCS Soil Data Access · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/usda-nrcs-soil-data-access.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sdmdataaccess-nrcs-usda%2Fsoils-soil-map-units#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up what soils exist at a US latitude/longitude coordinate or list the largest soil map units in a county soil survey area.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sdmdataaccess-nrcs-usda%2Fsoils-soil-map-units#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sdmdataaccess-nrcs-usda%2Fsoils-soil-map-units#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sdmdataaccess-nrcs-usda/soils-soil-map-units", "areasymbol": "TN187"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sdmdataaccess-nrcs-usda/soils-soil-map-units', {'areasymbol': 'TN187'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sdmdataaccess-nrcs-usda/soils-soil-map-units", {
  "areasymbol": "TN187"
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
	result, err := c.Run(ctx, "sdmdataaccess-nrcs-usda/soils-soil-map-units", sandbase.Params{
		"areasymbol": "TN187",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sdmdataaccess-nrcs-usda/soils-soil-map-units` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of soil map units to return.  |
| `latitude` | number |  | WGS84 latitude in decimal degrees (must be paired with longitude).  |
| `longitude` | number |  | WGS84 longitude in decimal degrees (must be paired with latitude).  |
| `areasymbol` | string |  | Five-character SSURGO soil survey area symbol (e.g. IA015). Mutually exclusive with latitude/longitude. Pattern: ^[A-Za-z]{2}[0-9]{3}$.  |

## Details

This API returns USDA SSURGO soil map unit records containing soil names, extent in acres, drainage conditions, and agricultural classifications. Requests accept either a five-character soil survey area symbol or a pair of WGS84 latitude and longitude coordinates. An optional limit parameter restricts the number of returned map units.

### Use cases

- Identify the soil series, drainage class, and hydrologic group at a specific GPS coordinate.
- Rank and list the largest soil map units by acreage across a county soil survey area.
- Check farmland classification and capability ratings for agricultural land appraisals.
- Screen sites for stormwater runoff risks using hydrologic groups and flooding frequency indicators.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sdmdataaccess-nrcs-usda/soils-soil-map-units" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"areasymbol": "TN187"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `areasymbol` | string | No | Five-character SSURGO soil survey area symbol (e.g. IA015). Mutually exclusive with latitude/longitude. Pattern: ^[A-Za-z]{2}[0-9]{3}$. |
| `latitude` | number | No | WGS84 latitude in decimal degrees (must be paired with longitude). |
| `limit` | number | No | Maximum number of soil map units to return. |
| `longitude` | number | No | WGS84 longitude in decimal degrees (must be paired with latitude). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "map_units": [
    {
      "acres": 32467,
      "area_name": "Williamson County, Tennessee",
      "areasymbol": "TN187",
      "capability_class": "7",
      "drainage_class": "Somewhat excessively drained",
      "farmland_class": "Not prime farmland",
      "flooding_frequency": "None",
      "hydrologic_group": "A",
      "kind": "Consociation",
      "mukey": "523471",
      "musym": "BoE",
      "name": "Bodine gravelly silt loam, 20 to 40 percent slopes",
      "ponding_frequency_pct": 0
    }
  ],
  "returned_count": 25
}
```

### Response fields

| Field | Meaning |
|---|---|
| `map_units[].mukey` | The unique numerical identifier for the soil map unit in the SSURGO database. |
| `map_units[].name` | Descriptive name of the soil map unit, typically including series, texture, and slope range. |
| `map_units[].acres` | Total extent of the map unit within the survey area, represented as an integer in acres. |
| `map_units[].drainage_class` | Natural drainage classification of the soil, such as 'Well drained' or null for non-soil features. |
| `map_units[].farmland_class` | Designation of agricultural significance, such as 'All areas are prime farmland' or 'Not prime farmland'. |
| `map_units[].hydrologic_group` | Runoff potential category assigned by the NRCS, or null if unrated. |
| `map_units[].capability_class` | Numeric Land Capability Classification rating indicating cultivation limitations from 1 (fewest) to 8 (most severe). |
| `returned_count` | Total count of soil map units included in the response. |

### Notes

- Requests must provide either an `areasymbol` (two letters followed by three digits, such as 'TN187') or both `latitude` and `longitude`; these input modes are mutually exclusive.
- Attributes such as `drainage_class` and `hydrologic_group` can return `null` on complex, miscellaneous, or non-soil land types like rock outcrops.
- Use [sdmdataaccess-nrcs-usda/soils-soil-map-unit](soils-soil-map-unit.md) to fetch detailed component data for a specific `mukey`.
- Survey area symbols can be identified using [sdmdataaccess-nrcs-usda/survey-areas-soil-survey-area](survey-areas-soil-survey-area.md).
- Data comes from USDA NRCS Soil Data Access and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sdmdataaccess-nrcs-usda/soils-soil-map-units.json`](../../../catalog/models/sdmdataaccess-nrcs-usda/soils-soil-map-units.json) · Store page: https://www.sandbase.ai/model/sdmdataaccess-nrcs-usda/soils-soil-map-units
