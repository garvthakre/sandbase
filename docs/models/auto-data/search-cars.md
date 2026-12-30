# Auto-Data.net Automotive Specifications Search Cars API: pricing, parameters and code examples

`auto-data/search-cars` · data API · Auto-Data.net Automotive Specifications · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/auto-data-net-automotive-specifications.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=auto-data%2Fsearch-cars#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding vehicle modifications across brands or within a brand matching technical specs such as minimum horsepower, electric/hybrid powertrain, AWD drivetrain, or body style.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=auto-data%2Fsearch-cars#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=auto-data%2Fsearch-cars#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "auto-data/search-cars", "brand_id": 64, "min_power_hp": 500}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('auto-data/search-cars', {'brand_id': 64, 'min_power_hp': 500})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("auto-data/search-cars", {
  "brand_id": 64,
  "min_power_hp": 500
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
	result, err := c.Run(ctx, "auto-data/search-cars", sandbase.Params{
		"brand_id": 64,
		"min_power_hp": 500,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/auto-data/search-cars` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based results page number (default 1).  |
| `sort` | string |  | Server-side sort order.  |
| `limit` | number |  | Maximum items to return from the page (default 20).  |
| `brand_id` | number |  | Numeric brand_id from list_brands (e.g. 64 for Porsche, 86 for BMW, 40 for Toyota).  |
| `max_year` | number |  | Maximum end-of-production year.  |
| `min_year` | number |  | Minimum start-of-production year.  |
| `body_type` | string |  | Body style filter.  |
| `fuel_type` | string |  | Fuel type filter.  |
| `drivetrain` | string |  | Drive wheel filter (rwd, fwd, awd).  |
| `powertrain` | string |  | Powertrain architecture filter.  |
| `max_power_hp` | number |  | Maximum horsepower (Hp).  |
| `min_power_hp` | number |  | Minimum horsepower (Hp).  |

## Details

This API searches vehicle configurations by technical attributes such as horsepower, production year, drivetrain, body style, powertrain architecture, and brand ID. It returns a paginated list of matching vehicle records containing key performance highlights, production status, and direct reference identifiers. All request criteria are optional, allowing broad cross-brand lookups or narrow specific searches.

### Use cases

- Filter vehicle models by minimum horsepower to compile lists of high-performance cars.
- Identify all electric vehicles (BEV) or hybrids produced within a specific model year range.
- Find all all-wheel drive (AWD) sedans from a specific manufacturer brand ID.
- Locate specific modification IDs and slugs to query detailed technical specifications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/auto-data/search-cars" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"brand_id": 64, "min_power_hp": 500}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `body_type` | string | No | Body style filter. |
| `brand_id` | number | No | Numeric brand_id from list_brands (e.g. 64 for Porsche, 86 for BMW, 40 for Toyota). |
| `drivetrain` | string | No | Drive wheel filter (rwd, fwd, awd). |
| `fuel_type` | string | No | Fuel type filter. |
| `limit` | number | No | Maximum items to return from the page (default 20). |
| `max_power_hp` | number | No | Maximum horsepower (Hp). |
| `max_year` | number | No | Maximum end-of-production year. |
| `min_power_hp` | number | No | Minimum horsepower (Hp). |
| `min_year` | number | No | Minimum start-of-production year. |
| `page` | number | No | 1-based results page number (default 1). |
| `powertrain` | string | No | Powertrain architecture filter. |
| `sort` | string | No | Server-side sort order. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "has_next_page": true,
  "items": [
    {
      "car_id": 56900,
      "highlights": [
        "260 km/h"
      ],
      "image_url": "https://www.auto-data.net/images/f32/Porsche-Cayenne-IV-Coupe-Electric_thumb.jpg",
      "in_production": true,
      "name": "Porsche Cayenne IV Coupe Electric Turbo 113 kWh (1156 Hp)",
      "powertrain": "BEV",
      "slug": "porsche-cayenne-iv-coupe-electric-turbo-113-kwh-1156hp-56900",
      "url": "https://www.auto-data.net/en/porsche-cayenne-iv-coupe-electric-turbo-113-kwh-1156hp-56900",
      "years": "2026 –"
    }
  ],
  "page": 1,
  "returned": 10,
  "total_pages": 4,
  "url": "https://www.auto-data.net/en/results?marki_id%5B%5D=64&power=500"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `has_next_page` | Boolean flag indicating whether additional pages of results are available after the current page. |
| `page` | The current 1-based page number returned in the response. |
| `total_pages` | The total number of result pages matching the search criteria. |
| `returned` | The total count of vehicle records included in the current response page. |
| `items[].car_id` | Unique numeric identifier for the specific vehicle modification. |
| `items[].name` | The complete descriptive name of the vehicle trim, including engine displacement or battery capacity and horsepower rating. |
| `items[].highlights[]` | Summary performance metrics for the vehicle, such as top speed in km/h, 0-100 acceleration in seconds, electric range in km, or fuel consumption in l/100 km. |
| `items[].in_production` | Boolean status showing true if the vehicle is currently in active commercial production, false otherwise. |
| `items[].powertrain` | The powertrain architecture type, such as BEV or ICE. |
| `items[].years` | The production year range as a display string, showing the start year and optional end year or active indicator. |

### Notes

- Numeric brand identifiers can be looked up using [auto-data/list-brands](list-brands.md).
- Pagination is 1-based via the `page` parameter, with results per page adjusted using the `limit` parameter (defaults to 20).
- The returned `car_id` values can be passed directly to [auto-data/get-car-specs](get-car-specs.md) to retrieve complete technical sheets.
- The `drivetrain` parameter accepts specific lower-case codes: `rwd`, `fwd`, or `awd`.
- Data comes from Auto-Data.net Automotive Specifications and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/auto-data/search-cars.json`](../../../catalog/models/auto-data/search-cars.json) · Store page: https://www.sandbase.ai/model/auto-data/search-cars
