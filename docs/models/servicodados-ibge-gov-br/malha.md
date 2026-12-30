# IBGE service data API Malha API: pricing, parameters and code examples

`servicodados-ibge-gov-br/malha` · data API · IBGE service data API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ibge-service-data-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=servicodados-ibge-gov-br%2Fmalha#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Draw or geo-join a Brazilian state, municipality or region; get its centroid and area in km2.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=servicodados-ibge-gov-br%2Fmalha#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=servicodados-ibge-gov-br%2Fmalha#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "servicodados-ibge-gov-br/malha", "id": "3550308", "nivel": "municipios"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('servicodados-ibge-gov-br/malha', {'id': '3550308', 'nivel': 'municipios'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("servicodados-ibge-gov-br/malha", {
  "id": "3550308",
  "nivel": "municipios"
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
	result, err := c.Run(ctx, "servicodados-ibge-gov-br/malha", sandbase.Params{
		"id": "3550308",
		"nivel": "municipios",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/servicodados-ibge-gov-br/malha` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string | yes | IBGE code (35 or SP for a state, 3550308 for a municipality, BR for the country). Pattern: ^[A-Za-z0-9]{1,9}$.  |
| `nivel` | string | yes | Nivel.  |
| `qualidade` | string |  | Qualidade.  |
| `intrarregiao` | string |  | Split the mesh into the localities of this level (e.g. municipio inside a state).  |

## Details

This API returns the geographic boundary mesh and spatial metadata for a specified Brazilian administrative locality in GeoJSON format. It requires the geographic level (`nivel`) and the locality code (`id`), with optional parameters to control geometric simplification quality and subdivide the mesh into internal regions. Responses combine standard GeoJSON feature collections with locality metadata, including land area, centroid coordinates, and bounding coordinates.

### Use cases

- Rendering administrative boundary overlays for Brazilian municipalities and states on interactive web maps.
- Performing spatial joins to link customer or asset coordinates to specific IBGE administrative areas.
- Extracting official locality surface area values in square kilometers and centroid points for geographic analysis.
- Generating subdivided choropleth map layers by splitting a state or region into its constituent municipalities.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/servicodados-ibge-gov-br/malha" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "3550308", "nivel": "municipios", "qualidade": "minima"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes | IBGE code (35 or SP for a state, 3550308 for a municipality, BR for the country). Pattern: ^[A-Za-z0-9]{1,9}$. |
| `intrarregiao` | string | No | Split the mesh into the localities of this level (e.g. municipio inside a state). |
| `nivel` | string | Yes | Nivel. |
| `qualidade` | string | No | Qualidade. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "feature_count": 1,
  "geojson": {
    "features": [
      {
        "geometry": {
          "coordinates": [
            [
              [
                -46.8061
              ]
            ]
          ],
          "type": "Polygon"
        },
        "properties": {
          "codarea": "3550308"
        },
        "type": "Feature"
      }
    ],
    "type": "FeatureCollection"
  },
  "id": "3550308",
  "metadados": {
    "area": {
      "dimensao": "1522.683",
      "unidade": {
        "id": "km2",
        "nome": "Quilômetros quadrados"
      }
    },
    "centroide": {
      "latitude": -23.6504,
      "longitude": -46.6482
    },
    "id": "3550308",
    "nivel-geografico": "município",
    "nome": "São Paulo",
    "regiao-limitrofe": [
      {
        "latitude": -23.3568,
        "longitude": -46.8263
      }
    ]
  },
  "nivel": "municipios",
  "observed_at_ms": 1798477814349,
  "source_url": "https://servicodados.ibge.gov.br/api/v4/malhas/municipios/3550308?formato=application%2Fvnd.geo%2Bjson&qualidade=minima"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `feature_count` | The total number of GeoJSON features returned in the geometry collection. |
| `geojson.features[].geometry.coordinates` | Array of coordinate pairs representing longitude and latitude points that form the boundary polygons. |
| `geojson.features[].properties.codarea` | The IBGE locality code identifying the specific geographic feature. |
| `metadados.area.dimensao` | The total measured area of the locality represented as a numeric string. |
| `metadados.area.unidade.id` | The measurement unit for the area value, typically km2 (square kilometers). |
| `metadados.centroide.latitude` | The latitude of the locality's geographic centroid in decimal degrees. |
| `metadados.centroide.longitude` | The longitude of the locality's geographic center in decimal degrees. |
| `metadados.nome` | The official name of the administrative locality. |
| `metadados.regiao-limitrofe[]` | Coordinate objects specifying the latitude and longitude bounds of the locality's bounding box. |

### Notes

- Locality identifiers (`id`) accept standard IBGE numeric codes or two-letter state abbreviations, which can be retrieved using [servicodados-ibge-gov-br/localidades](localidades.md).
- Set `qualidade` to `minima` for typical web mapping; setting it to `maxima` yields unsimplified boundaries that can result in multi-megabyte payloads.
- The optional `intrarregiao` parameter breaks down the requested locality into subordinate units, such as returning all municipalities within a given state mesh.
- Data comes from IBGE service data API and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/servicodados-ibge-gov-br/malha.json`](../../../catalog/models/servicodados-ibge-gov-br/malha.json) · Store page: https://www.sandbase.ai/model/servicodados-ibge-gov-br/malha
