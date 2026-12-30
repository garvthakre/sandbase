# Auto-Data.net Automotive Specifications Get Car Specs API: pricing, parameters and code examples

`auto-data/get-car-specs` · data API · Auto-Data.net Automotive Specifications · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/auto-data-net-automotive-specifications.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=auto-data%2Fget-car-specs#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Reading detailed technical data for a specific vehicle modification URL or car_slug.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=auto-data%2Fget-car-specs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=auto-data%2Fget-car-specs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "auto-data/get-car-specs", "car_slug": "porsche-911-992-facelift-2024-gt3-4.0-510hp-pdk-52991"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('auto-data/get-car-specs', {'car_slug': 'porsche-911-992-facelift-2024-gt3-4.0-510hp-pdk-52991'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("auto-data/get-car-specs", {
  "car_slug": "porsche-911-992-facelift-2024-gt3-4.0-510hp-pdk-52991"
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
	result, err := c.Run(ctx, "auto-data/get-car-specs", sandbase.Params{
		"car_slug": "porsche-911-992-facelift-2024-gt3-4.0-510hp-pdk-52991",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/auto-data/get-car-specs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full Auto-Data.net vehicle specification URL (e.g. https://www.auto-data.net/en/porsche-911-992-facelift-2024-gt3-4.0-510hp-pdk-52991).  |
| `car_slug` | string |  | Car modification path slug (e.g. porsche-911-992-facelift-2024-gt3-4.0-510hp-pdk-52991).  |

## Details

This API retrieves detailed technical specifications for a specific vehicle modification from Auto-Data.net. It accepts either a car modification slug or a full specification URL as input. The response provides normalized headline performance and dimension metrics along with categorized technical tables.

### Use cases

- Populating vehicle specification sheets and comparison tables in automotive web portals.
- Validating engine output, gearbox type, and drivetrain setups for automotive part-matching systems.
- Displaying normalized performance metrics such as acceleration, top speed, and fuel economy in car listings.
- Extracting vehicle dimensions, weight, and seat counts for fleet logistics and transport planning.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/auto-data/get-car-specs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"car_slug": "porsche-911-992-facelift-2024-gt3-4.0-510hp-pdk-52991"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `car_slug` | string | No | Car modification path slug (e.g. porsche-911-992-facelift-2024-gt3-4.0-510hp-pdk-52991). |
| `url` | string | No | Full Auto-Data.net vehicle specification URL (e.g. https://www.auto-data.net/en/porsche-911-992-facelift-2024-gt3-4.0-510hp-pdk-52991). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "acceleration_0_100": "3.4 sec",
  "body_type": "Coupe",
  "brand": "Porsche",
  "breadcrumbs": [
    "Home"
  ],
  "car_id": 52991,
  "doors": "2",
  "drivetrain": "Rear wheel drive",
  "fuel_consumption_combined": "13.8 l/100 km",
  "gearbox": "7 gears, automatic transmission PDK",
  "generation": "911 (992, facelift 2024)",
  "height": "1279 mm",
  "image_url": "https://www.auto-data.net/images/f81/Porsche-911-992-facelift-2024.jpg",
  "kerb_weight": "1479 kg",
  "length": "4570 mm",
  "model": "911",
  "modification": "GT3 4.0 (510 Hp) PDK",
  "power": "510 Hp",
  "powertrain_architecture": "Internal Combustion engine",
  "production_end": null,
  "production_start": "October, 2024",
  "seats": "2",
  "sections": [
    {
      "specs": [
        {
          "name": "Brand",
          "secondary": null,
          "value": "Porsche"
        }
      ],
      "title": "General information"
    }
  ],
  "title": "Porsche 911 (992, facelift 2024) GT3 4.0 (510 Hp) PDK",
  "top_speed": "311 km/h",
  "torque": "450 Nm",
  "url": "https://www.auto-data.net/en/porsche-911-992-facelift-2024-gt3-4.0-510hp-pdk-52991",
  "wheelbase": "2457 mm",
  "width": "1852 mm"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `car_id` | Unique integer identifier for the specific vehicle modification. |
| `acceleration_0_100` | Vehicle acceleration time from 0 to 100 km/h, formatted as a string with seconds. |
| `top_speed` | Maximum vehicle speed, reported as a string with km/h units. |
| `power` | Total engine output, formatted as a string with horsepower (Hp). |
| `torque` | Peak engine torque output, reported as a string in Newton-meters (Nm). |
| `fuel_consumption_combined` | Combined fuel economy figure formatted as a string in liters per 100 km. |
| `production_start` | Month and year when production started, formatted as a string. |
| `sections[].title` | Category name for a group of detailed specifications, such as General information or Engine specs. |
| `sections[].specs[].secondary` | Alternative measurement units or equivalent imperial values for a specification metric, or null if not available. |

### Notes

- You must identify the vehicle using either the `car_slug` or the full Auto-Data.net `url`.
- If a vehicle is currently in production, the `production_end` field will return `null`.
- You can discover valid car slugs and model identifiers using [auto-data/search-cars](search-cars.md) or [auto-data/get-model-generations](get-model-generations.md).
- Data comes from Auto-Data.net Automotive Specifications and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/auto-data/get-car-specs.json`](../../../catalog/models/auto-data/get-car-specs.json) · Store page: https://www.sandbase.ai/model/auto-data/get-car-specs
