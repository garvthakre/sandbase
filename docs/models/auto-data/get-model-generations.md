# Auto-Data.net Automotive Specifications Get Model Generations API: pricing, parameters and code examples

`auto-data/get-model-generations` · data API · Auto-Data.net Automotive Specifications · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/auto-data-net-automotive-specifications.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=auto-data%2Fget-model-generations#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Get vehicle model generations, production year spans, body styles, and engine modification lists using a model slug or full URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=auto-data%2Fget-model-generations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=auto-data%2Fget-model-generations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "auto-data/get-model-generations", "model_slug": "porsche-911-model-724"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('auto-data/get-model-generations', {'model_slug': 'porsche-911-model-724'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("auto-data/get-model-generations", {
  "model_slug": "porsche-911-model-724"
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
	result, err := c.Run(ctx, "auto-data/get-model-generations", sandbase.Params{
		"model_slug": "porsche-911-model-724",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/auto-data/get-model-generations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full Auto-Data.net model URL (e.g. https://www.auto-data.net/en/porsche-911-model-724).  |
| `limit` | number |  | Maximum generations to return (default 30).  |
| `model_slug` | string |  | Model path slug (e.g. porsche-911-model-724) from get_brand_models.  |

## Details

This API retrieves all production generations and revisions for a specified vehicle model, such as the Porsche 911. It accepts either a model slug or a full model URL, along with an optional results limit. The returned data includes production year spans, powertrain types, body styles, dimensions, and lists of specific modification configurations.

### Use cases

- Browse all historical and current production generations for a specific car model.
- Retrieve engine modification slugs to look up detailed technical configurations in downstream requests.
- Compare dimensions, body configurations, and power outputs across different generations of a vehicle.
- Check whether a specific model generation is currently in active production.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/auto-data/get-model-generations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model_slug": "porsche-911-model-724"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum generations to return (default 30). |
| `model_slug` | string | No | Model path slug (e.g. porsche-911-model-724) from get_brand_models. |
| `url` | string | No | Full Auto-Data.net model URL (e.g. https://www.auto-data.net/en/porsche-911-model-724). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brand": "Porsche",
  "generations": [
    {
      "body_types": [
        "Coupe"
      ],
      "dimensions": "4570 × 1900 × 1303 mm",
      "generation_id": 10036,
      "image_url": "https://www.auto-data.net/images/f67/Porsche-911-992-facelift-2024_thumb_1.jpg",
      "in_production": true,
      "modifications": [
        {
          "car_id": 55303,
          "name": "Turbo S 3.6 (711 Hp) T-Hybrid PDK (Most powerful)",
          "slug": "porsche-911-992-facelift-2024-turbo-s-3.6-711hp-t-hybrid-pdk-55303",
          "url": "https://www.auto-data.net/en/porsche-911-992-facelift-2024-turbo-s-3.6-711hp-t-hybrid-pdk-55303"
        }
      ],
      "modifications_count": 9,
      "name": "Porsche 911 (992, facelift 2024)",
      "power_range": "from 394 to 711 Hp",
      "powertrains": [
        "ICE"
      ],
      "slug": "porsche-911-992-facelift-2024-generation-10036",
      "url": "https://www.auto-data.net/en/porsche-911-992-facelift-2024-generation-10036",
      "years": "2024 –"
    }
  ],
  "model": "Porsche 911",
  "model_id": 724,
  "returned": 30,
  "total": 42,
  "url": "https://www.auto-data.net/en/porsche-911-model-724"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `brand` | The name of the vehicle manufacturer. |
| `model` | The general name of the vehicle model. |
| `total` | The total number of generations available for the specified model. |
| `generations[].name` | The complete generation name, including chassis code and facelift year where applicable. |
| `generations[].years` | The production time span for the generation as a string, showing start year and end year or an open dash if ongoing. |
| `generations[].dimensions` | Exterior vehicle measurements formatted as length × width × height in millimeters (mm). |
| `generations[].power_range` | The minimum and maximum engine horsepower ratings available in this generation. |
| `generations[].in_production` | A boolean indicating whether this specific generation is currently being manufactured. |
| `generations[].modifications[].slug` | The unique URL identifier for a specific car engine variant and trim. |
| `generations[].powertrains[]` | Engine powertrain classification codes, such as ICE (internal combustion engine) or FHEV (full hybrid electric vehicle). |

### Notes

- Models can be queried using either `model_slug` (derived from [auto-data/get-brand-models](get-brand-models.md)) or the full `url` parameter.
- The `limit` parameter caps the number of generation entries returned, defaulting to 30 when omitted.
- Modification slugs returned in `generations[].modifications[].slug` can be passed to [auto-data/get-car-specs](get-car-specs.md) for full engine and mechanical specifications.
- Data comes from Auto-Data.net Automotive Specifications and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/auto-data/get-model-generations.json`](../../../catalog/models/auto-data/get-model-generations.json) · Store page: https://www.sandbase.ai/model/auto-data/get-model-generations
