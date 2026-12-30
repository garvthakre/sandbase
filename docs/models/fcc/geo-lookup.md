# FCC Geo Lookup API: pricing, parameters and code examples

`fcc/geo-lookup` · data API · FCC · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fcc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fcc%2Fgeo-lookup#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Map a latitude/longitude to its census block FIPS, county and FCC licensing market areas.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fcc%2Fgeo-lookup#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fcc%2Fgeo-lookup#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fcc/geo-lookup", "latitude": 38.8977, "longitude": -77.0365}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fcc/geo-lookup', {'latitude': 38.8977, 'longitude': -77.0365})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fcc/geo-lookup", {
  "latitude": 38.8977,
  "longitude": -77.0365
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
	result, err := c.Run(ctx, "fcc/geo-lookup", sandbase.Params{
		"latitude": 38.8977,
		"longitude": -77.0365,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fcc/geo-lookup` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `latitude` | number | yes | Latitude.  |
| `longitude` | number | yes | Longitude.  |
| `census_year` | string |  | Census year.  |

## Details

The FCC Geo Lookup API resolves a coordinate pair into administrative and regulatory geographies. Given a latitude, longitude, and census year, it returns the matching US census block, county, state, and specific FCC telecommunication licensing market areas.

### Use cases

- Identify the 15-digit Census Block FIPS code associated with a specific address coordinate.
- Map user or asset locations to FCC spectrum licensing regions such as CMA, BTA, and PEA identifiers.
- Lookup county and state FIPS codes without downloading entire boundary shapefiles.
- Enrich geographic points with census block population counts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fcc/geo-lookup" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"census_year": "2020", "latitude": 38.8977, "longitude": -77.0365}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `census_year` | string | No | Census year. |
| `latitude` | number | Yes | Latitude. |
| `longitude` | number | Yes | Longitude. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "areas": [
    {
      "bbox": [
        -77.039478
      ],
      "block_fips": "110019800001034",
      "block_population": 10,
      "county_fips": "11001",
      "county_name": "District of Columbia",
      "market_areas": {
        "amt": "AMT002",
        "bea": "BEA013",
        "bta": "BTA461",
        "cma": "CMA008",
        "eag": "EAG702",
        "ivm": "IVM008",
        "mea": "MEA005",
        "mta": "MTA010",
        "pea": "PEA005",
        "rea": "REA002",
        "rpc": "RPC002",
        "vpc": "VPC002"
      },
      "state_code": "DC",
      "state_fips": "11",
      "state_name": "District of Columbia"
    }
  ],
  "census_year": "2020",
  "latitude": 38.8977,
  "longitude": -77.0365,
  "observed_at_ms": 1798476803897,
  "query_url": "https://geo.fcc.gov/api/census/area?lat=38.8977&lon=-77.0365&censusYear=2020&format=json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `areas[].block_fips` | The 15-digit Federal Information Processing Series (FIPS) identifier for the census block. |
| `areas[].block_population` | The total population count recorded for the census block in the specified census year. |
| `areas[].county_fips` | The five-digit FIPS code representing the county. |
| `areas[].county_name` | The full legal name of the county or county equivalent. |
| `areas[].state_code` | The two-letter postal abbreviation for the state or territory. |
| `areas[].market_areas.cma` | The Cellular Market Area (CMA) licensing identifier for the location. |
| `areas[].market_areas.pea` | The Partial Economic Area (PEA) spectrum auction identifier for the location. |
| `census_year` | The decennial census reference year used to delineate the boundaries, as a string. |

### Notes

- Coordinates located outside of US census block coverage will return a not_found error status.
- Coordinates must be provided as decimal degrees via the latitude and longitude parameters.
- If you need to cross-reference location regulations against formal agency filings, consult [fcc/ecfs-filings](ecfs-filings.md).
- Data comes from FCC and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fcc/geo-lookup.json`](../../../catalog/models/fcc/geo-lookup.json) · Store page: https://www.sandbase.ai/model/fcc/geo-lookup
