# USDA NRCS Soil Data Access Survey Areas Soil Survey Area API: pricing, parameters and code examples

`sdmdataaccess-nrcs-usda/survey-areas-soil-survey-area` · data API · USDA NRCS Soil Data Access · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/usda-nrcs-soil-data-access.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sdmdataaccess-nrcs-usda%2Fsurvey-areas-soil-survey-area#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull SSURGO metadata, boundary coordinates, publication versions, and acreage for a US soil survey area using its five-character area symbol.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sdmdataaccess-nrcs-usda%2Fsurvey-areas-soil-survey-area#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sdmdataaccess-nrcs-usda%2Fsurvey-areas-soil-survey-area#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sdmdataaccess-nrcs-usda/survey-areas-soil-survey-area", "areasymbol": "TN187"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sdmdataaccess-nrcs-usda/survey-areas-soil-survey-area', {'areasymbol': 'TN187'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sdmdataaccess-nrcs-usda/survey-areas-soil-survey-area", {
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
	result, err := c.Run(ctx, "sdmdataaccess-nrcs-usda/survey-areas-soil-survey-area", sandbase.Params{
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

Same call via the path form: `POST /v1/api/sdmdataaccess-nrcs-usda/survey-areas-soil-survey-area` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `areasymbol` | string | yes | Five-character SSURGO soil survey area symbol (e.g. IA015). Pattern: ^[A-Za-z]{2}[0-9]{3}$.  |

## Details

This API returns SSURGO metadata, publication versions, and geographic extents for a specific US soil survey area. It takes a single five-character soil survey area symbol identifier as input. The response includes total acreage, mapping scale, responsible office, refresh timestamp, and boundary coordinates.

### Use cases

- Retrieve the geographic bounding box to frame a map over a specific county soil survey.
- Inspect spatial and tabular version numbers to determine whether a local soil dataset is outdated.
- Verify the publication scale and acreage of a survey area prior to spatial modeling.
- Determine the responsible agency and regional MLRA office managing a specific survey territory.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sdmdataaccess-nrcs-usda/survey-areas-soil-survey-area" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"areasymbol": "TN187"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `areasymbol` | string | Yes | Five-character SSURGO soil survey area symbol (e.g. IA015). Pattern: ^[A-Za-z]{2}[0-9]{3}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "acres": 373600,
  "agency_responsible": "Natural Resources Conservation Service",
  "area_name": "Williamson County, Tennessee",
  "area_type": "Non-MLRA Soil Survey Area",
  "areasymbol": "TN187",
  "bbox": {
    "max_lat": 36.052767291025,
    "max_lon": -86.6072116151714,
    "min_lat": 35.6965174459388,
    "min_lon": -87.2151883162502
  },
  "last_refreshed": "8/28/2026 7:06:07 PM",
  "mlra_office": "Amherst, MA",
  "project_scale": 15840,
  "survey_area_version": 21,
  "tabular_version": 21
}
```

### Response fields

| Field | Meaning |
|---|---|
| `acres` | Total area covered by the survey area, measured in acres. |
| `area_name` | Full descriptive name of the soil survey area, typically the county and state. |
| `areasymbol` | Five-character identifier for the survey area, matching two letters followed by three digits. |
| `bbox.max_lat` | Northernmost latitude of the survey area bounding box in decimal degrees. |
| `bbox.min_lon` | Westernmost longitude of the survey area bounding box in decimal degrees. |
| `last_refreshed` | Date and time when the survey area records were last updated. |
| `project_scale` | Scale ratio denominator used for the survey mapping, such as 15840 for 1:15,840. |
| `survey_area_version` | Integer version number for the spatial survey area boundary. |
| `tabular_version` | Integer version number for the underlying tabular soil attributes. |

### Notes

- The `areasymbol` parameter must follow the pattern of a two-letter state abbreviation followed by three digits (for example, `TN187`).
- Bounding box coordinates in `bbox` are expressed as decimal degrees.
- To retrieve individual soil map units within a survey area, use [sdmdataaccess-nrcs-usda/soils-soil-map-units](soils-soil-map-units.md).
- Data comes from USDA NRCS Soil Data Access and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sdmdataaccess-nrcs-usda/survey-areas-soil-survey-area.json`](../../../catalog/models/sdmdataaccess-nrcs-usda/survey-areas-soil-survey-area.json) · Store page: https://www.sandbase.ai/model/sdmdataaccess-nrcs-usda/survey-areas-soil-survey-area
