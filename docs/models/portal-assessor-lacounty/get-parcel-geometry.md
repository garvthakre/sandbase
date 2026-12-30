# Los Angeles County Assessor Portal Get Parcel Geometry API: pricing, parameters and code examples

`portal-assessor-lacounty/get-parcel-geometry` · data API · Los Angeles County Assessor Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/los-angeles-county-assessor-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=portal-assessor-lacounty%2Fget-parcel-geometry#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Parcel outline, gross area and perimeter, centroid, and map book/page ids for an AIN; the geometric complement to `get_parcel`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=portal-assessor-lacounty%2Fget-parcel-geometry#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=portal-assessor-lacounty%2Fget-parcel-geometry#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "portal-assessor-lacounty/get-parcel-geometry", "ain": "3061012028"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('portal-assessor-lacounty/get-parcel-geometry', {'ain': '3061012028'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("portal-assessor-lacounty/get-parcel-geometry", {
  "ain": "3061012028"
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
	result, err := c.Run(ctx, "portal-assessor-lacounty/get-parcel-geometry", sandbase.Params{
		"ain": "3061012028",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/portal-assessor-lacounty/get-parcel-geometry` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ain` | string | yes | 10-digit Assessor Identification Number (AIN), e.g. `3061012028`, or the same number as a 4-3-3 APN with hyphens or spaces (`3061-012-028`). Hyphens and spaces are stripped before the call; the portal API only accepts…  |
| `include_geometry` | boolean |  | Return the parcel polygon rings (WGS84 lon/lat). Default false.  |

## Details

This API retrieves spatial and administrative details for an active parcel in Los Angeles County using its Assessor Identification Number (AIN). It returns parcel boundaries, centroid coordinates, gross lot dimensions, map book URLs, situs addresses, and current assessment roll values. An optional parameter allows you to include full WGS84 polygon rings.

### Use cases

- Mapping parcel boundaries and centroids within geographic information systems (GIS).
- Calculating lot coverage ratios using the gross lot area in square feet.
- Retrieving direct PDF download links for official assessor map books and index pages.
- Validating parcel dimensions and perimeter measurements against recorded property deeds.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/portal-assessor-lacounty/get-parcel-geometry" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ain": "3061012028"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ain` | string | Yes | 10-digit Assessor Identification Number (AIN), e.g. `3061012028`, or the same number as a 4-3-3 APN with hyphens or spaces (`3061-012-028`). Hyphens and spaces are stripped before the call; the portal API only accepts the 10-digit form. Pattern: ^[0-9]{4}[- ]?[0-9]{3}[- ]?[0-9]{3}$. |
| `include_geometry` | boolean | No | Return the parcel polygon rings (WGS84 lon/lat). Default false. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agency": {
    "class_number": null,
    "name": null,
    "type": null
  },
  "ain": "3061012028",
  "apn": "3061-012-028",
  "area_sqft": 1724656.858853125,
  "assessor_index_map": "3061-NDX",
  "assessor_map": "3061-012",
  "buildings": [
    {
      "bathrooms": 0,
      "bedrooms": 0,
      "design_type": "0100",
      "effective_year": "1920",
      "index": 1,
      "quality_class": "D1B",
      "sqft_main": 435,
      "units": 1,
      "year_built": "1910"
    }
  ],
  "center": {
    "lat_lon": "34.426428, -117.867950",
    "latitude": 34.42642845,
    "longitude": -117.86794992,
    "x": 6601487.34045466,
    "y": 1977593.68740307
  },
  "geometry": null,
  "index_map_pdf_url": "https://maps.assessor.lacounty.gov/GeoCortex/Essentials/PAIS/REST/sites/PAIS/Resources/ParcelMap?f=file&MapId=3061-NDX-",
  "legal_description": "EX OF ST LOT 16 IN SEC   18 T   4N R  9W",
  "object_id": 546603,
  "observed_at_ms": 1798473527742,
  "parcel_create_date": 0,
  "parcel_map_pdf_url": "https://maps.assessor.lacounty.gov/GeoCortex/Essentials/PAIS/REST/sites/PAIS/Resources/ParcelMap?f=file&MapId=3061-012-",
  "parcel_type_code": 0,
  "perimeter_ft": 7645.090519794508,
  "portal_url": "https://portal.assessor.lacounty.gov/parceldetail/3061012028",
  "roll": {
    "fixture_exemption": 0,
    "fixture_value": 0,
    "homeowners_exemption": 0,
    "improvement_base_year": "2006",
    "improvement_value": 1384,
    "land_base_year": "2006",
    "land_value": 220230,
    "personal_property_exemption": 0,
    "personal_property_value": 0,
    "real_estate_exemption": 0,
    "year": "2026"
  },
  "situs": {
    "address": "CBN/DEVILS PUNCH BOWL/VIC 145STE",
    "city": "VALYERMO CA",
    "direction": null,
    "fraction": null,
    "full_address": "CBN/DEVILS PUNCH BOWL/VIC 145STE VALYERMO CA 93563",
    "house_number": "0",
    "street": "CBN/DEVILS PUNCH BOWL/VIC 145STE",
    "unit": null,
    "zip": "93563"
  },
  "source_url": "https://cache.gis.lacounty.gov/cache/rest/services/LACounty_Cache/LACounty_Parcel/MapServer/0/query?where=AIN%3D%273061012028%27&outFields=*&returnGeometry=f...",
  "spatial_change_date_ms": 1525085029000,
  "tax_rate_area": "16784",
  "tax_rate_city": "unincorporated",
  "use": {
    "code": "0100",
    "code_2": "01",
    "description": "Single",
    "type": "Residential"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `ain` | The 10-digit Assessor Identification Number identifying the parcel. |
| `area_sqft` | Gross parcel polygon area measured in square feet. |
| `perimeter_ft` | Total perimeter length of the parcel boundary in feet. |
| `center.latitude` | WGS84 latitude of the parcel's geographic centroid in decimal degrees. |
| `center.longitude` | WGS84 longitude of the parcel's geographic centroid in decimal degrees. |
| `geometry` | WGS84 polygon coordinates for the parcel boundary, populated only when include_geometry is set to true. |
| `parcel_map_pdf_url` | URL link to download the official assessor parcel map sheet in PDF format. |
| `roll.land_value` | Assessed property land value in whole dollars for the indicated roll year. |
| `situs.full_address` | Full physical street address of the parcel including city and ZIP code. |
| `buildings[].sqft_main` | Main square footage for an individual building structure on the parcel. |

### Notes

- The `ain` parameter accepts either a raw 10-digit string or a formatted 4-3-3 APN with hyphens or spaces, which are stripped before query execution.
- Set `include_geometry` to `true` to populate the `geometry` field with polygon coordinate rings; otherwise, it returns `null`.
- Only active parcels with valid spatial features are returned; non-existent or retired AINs result in a `not_found` response.
- For tabular assessor data without spatial measurements, use [portal-assessor-lacounty/get-parcel](get-parcel.md).
- Data comes from Los Angeles County Assessor Portal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/portal-assessor-lacounty/get-parcel-geometry.json`](../../../catalog/models/portal-assessor-lacounty/get-parcel-geometry.json) · Store page: https://www.sandbase.ai/model/portal-assessor-lacounty/get-parcel-geometry
