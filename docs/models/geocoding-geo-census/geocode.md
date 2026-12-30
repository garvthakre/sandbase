# US Census Bureau Geocoder Geocode API: pricing, parameters and code examples

`geocoding-geo-census/geocode` · data API · US Census Bureau Geocoder · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-census-bureau-geocoder.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=geocoding-geo-census%2Fgeocode#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use to check that a US address exists in the Census address ranges, to get coordinates for it, or to find the census tract, county or districts it is in (for example the 11-digit tract_geoid before pulling ACS…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=geocoding-geo-census%2Fgeocode#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=geocoding-geo-census%2Fgeocode#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "geocoding-geo-census/geocode", "address_param": "1600 Pennsylvania Ave NW, Washington, DC 20500"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('geocoding-geo-census/geocode', {'address_param': '1600 Pennsylvania Ave NW, Washington, DC 20500'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("geocoding-geo-census/geocode", {
  "address_param": "1600 Pennsylvania Ave NW, Washington, DC 20500"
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
	result, err := c.Run(ctx, "geocoding-geo-census/geocode", sandbase.Params{
		"address_param": "1600 Pennsylvania Ave NW, Washington, DC 20500",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/geocoding-geo-census/geocode` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | 5-digit ZIP or ZIP+4; the geocoder matches on the first five digits. Pattern: ^[0-9]{5}(-[0-9]{4})?$.  |
| `city` | string |  | City, such as New York. Pattern: ^[^\r\n]+$.  |
| `state` | string |  | State abbreviation or name, such as NY or New York. Pattern: ^[^\r\n]+$.  |
| `layers` | string |  | Geocoder layer ids or names, comma-separated, or all (19 layers, adding school districts, ZCTAs, metro and micro areas and more). Omit for the default 10 or so layers. The geocoder ignores an unknown layer. Pattern:…  |
| `street` | string |  | House number and street, such as 350 Fifth Avenue; needs zip, or city and state. Pattern: ^[^\r\n]+$.  |
| `vintage` | string |  | Geography release for the benchmark, such as Current_Current (the default for Public_AR_Current), ACS2025_Current, Census2020_Current, or Census2020_Census2020 and Census2010_Census2020 with Public_AR_Census2020.…  |
| `benchmark` | string |  | Address-range release: Public_AR_Current (default), Public_AR_ACS2026, Public_AR_LUCA or Public_AR_Census2020. An unknown name fails as invalid_input listing the valid ones. Pattern: ^[A-Za-z0-9_]{1,60}$.  |
| `geographies` | boolean |  | Also return the census codes and layers containing each match. false is a locations-only match.  |
| `address_param` | string |  | The whole address on one line, such as 1600 Pennsylvania Ave NW, Washington, DC 20500. Do not combine with street, city, state or zip. Pattern: ^[^\r\n]+$.  |

## Details

This API matches a single US address against the US Census Bureau TIGER address database and returns standardized address components, interpolated coordinates, and census boundary identifiers. It accepts either a single full-line address string or separated street, city, state, and ZIP parameters. When geography matching is enabled, it also returns containing census administrative units such as tracts, blocks, and legislative districts.

### Use cases

- Retrieve an 11-digit census tract GEOID for an address to join against American Community Survey (ACS) statistical tables.
- Convert street addresses into interpolated latitude and longitude coordinates for spatial analysis.
- Determine which state legislative or congressional districts contain a given property.
- Standardize unstructured single-line address strings into parsed postal components like street prefix, type, and suffix.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/geocoding-geo-census/geocode" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"address_param": "1600 Pennsylvania Ave NW, Washington, DC 20500"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | No | The whole address on one line, such as 1600 Pennsylvania Ave NW, Washington, DC 20500. Do not combine with street, city, state or zip. Pattern: ^[^\r\n]+$. |
| `benchmark` | string | No | Address-range release: Public_AR_Current (default), Public_AR_ACS2026, Public_AR_LUCA or Public_AR_Census2020. An unknown name fails as invalid_input listing the valid ones. Pattern: ^[A-Za-z0-9_]{1,60}$. |
| `city` | string | No | City, such as New York. Pattern: ^[^\r\n]+$. |
| `geographies` | boolean | No | Also return the census codes and layers containing each match. false is a locations-only match. |
| `layers` | string | No | Geocoder layer ids or names, comma-separated, or all (19 layers, adding school districts, ZCTAs, metro and micro areas and more). Omit for the default 10 or so layers. The geocoder ignores an unknown layer. Pattern: ^[^\r\n]+$. |
| `state` | string | No | State abbreviation or name, such as NY or New York. Pattern: ^[^\r\n]+$. |
| `street` | string | No | House number and street, such as 350 Fifth Avenue; needs zip, or city and state. Pattern: ^[^\r\n]+$. |
| `vintage` | string | No | Geography release for the benchmark, such as Current_Current (the default for Public_AR_Current), ACS2025_Current, Census2020_Current, or Census2020_Census2020 and Census2010_Census2020 with Public_AR_Census2020. Defaults to the benchmark's default vintage. An unknown name fails as invalid_input listing the valid ones. Pattern: ^[A-Za-z0-9_]{1,60}$. |
| `zip` | string | No | 5-digit ZIP or ZIP+4; the geocoder matches on the first five digits. Pattern: ^[0-9]{5}(-[0-9]{4})?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "benchmark": {
    "description": "Public Address Ranges - Current Benchmark",
    "name": "Public_AR_Current"
  },
  "match_count": 1,
  "matches": [
    {
      "address_range": {
        "from": "1600",
        "side": "L",
        "to": "1648"
      },
      "census": {
        "block": "1034",
        "block_geoid": "110019800001034",
        "block_group": "1",
        "county_fips": "001",
        "county_name": "District of Columbia",
        "state": "DC",
        "state_fips": "11",
        "state_name": "District of Columbia",
        "tract": "980000",
        "tract_geoid": "11001980000"
      },
      "components": {
        "city": "WASHINGTON",
        "pre_direction": null,
        "pre_qualifier": null,
        "pre_type": null,
        "state": "DC",
        "street_name": "PENNSYLVANIA",
        "suffix_direction": "NW",
        "suffix_qualifier": null,
        "suffix_type": "AVE",
        "urbanization": null,
        "zip": "20500"
      },
      "geographies": [
        {
          "area_land_m2": 158318974,
          "area_water_m2": 18707004,
          "attributes": {
            "BASENAME": "Delegate District (at Large)",
            "CD120": "98",
            "CDSESSN": "120",
            "CENTLAT": "+38.9047586",
            "CENTLON": "-077.0162860",
            "FUNCSTAT": "N",
            "LSADC": "C4",
            "STATE": "11",
            "STGEOMETRY_Area": 292742530.9541352,
            "STGEOMETRY_Length": 86300.89857680116
          },
          "geoid": "1198",
          "internal_point": {
            "latitude": 38.9042429,
            "longitude": -77.0165243
          },
          "layer": "120th Congressional Districts",
          "mtfcc": "G5200",
          "name": "Delegate District (at Large)"
        }
      ],
      "latitude": 38.898702605245,
      "longitude": -77.035189204737,
      "matched_address": "1600 PENNSYLVANIA AVE NW, WASHINGTON, DC, 20500",
      "street_line": "1600 PENNSYLVANIA AVE NW",
      "tiger_line_id": "76225813"
    }
  ],
  "observed_at_ms": 1798477716359,
  "query": {
    "address": "1600 Pennsylvania Ave NW, Washington, DC 20500",
    "city": null,
    "state": null,
    "street": null,
    "zip": null
  },
  "source_url": "https://geocoding.geo.census.gov/geocoder/geographies/onelineaddress?address=1600+Pennsylvania+Ave+NW%2C+Washington%2C+DC+20500&benchmark=Public_AR_Current&v...",
  "vintage": {
    "description": "Current Vintage - Current Benchmark",
    "name": "Current_Current"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `match_count` | Total number of address candidate matches found for the query. |
| `matches[].matched_address` | Full standardized address string returned by the matching engine. |
| `matches[].latitude` | Interpolated latitude of the address along the matched street segment in decimal degrees. |
| `matches[].longitude` | Interpolated longitude of the address along the matched street segment in decimal degrees. |
| `matches[].census.tract_geoid` | The 11-digit standard Census GEOID identifying the tract containing the matched point. |
| `matches[].census.block_geoid` | The 15-digit standard Census GEOID identifying the specific census block. |
| `matches[].address_range` | TIGER road segment address range bounding the match, including start number, end number, and street side (such as L or R). |
| `matches[].tiger_line_id` | Identifier of the matched TIGER line segment in the Census road database. |
| `matches[].geographies[]` | Census boundary layers containing the location, including layer name, land area, water area, and interior centroid coordinates. |

### Notes

- Provide either `address_param` as a single line or `street` paired with either `zip` or both `city` and `state`; do not mix single-line and component fields.
- Coordinates are interpolated along TIGER street segments rather than derived from rooftop or parcel boundary data, and the service does not validate USPS deliverability, unit numbers, or PO boxes.
- If no match is found, `matches` returns an empty array accompanied by a `no_match` warning, while ambiguous addresses yield multiple items in `matches`.
- To look up boundary and census district metadata directly from known coordinates instead of an address, use [geocoding-geo-census/geographies-at](geographies-at.md).
- Data comes from US Census Bureau Geocoder and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/geocoding-geo-census/geocode.json`](../../../catalog/models/geocoding-geo-census/geocode.json) · Store page: https://www.sandbase.ai/model/geocoding-geo-census/geocode
