# LIFULL HOME'S Unit Details API: pricing, parameters and code examples

`homes-co-jp/get-unit` · data API · LIFULL HOME'S · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lifull-home-s.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=homes-co-jp%2Fget-unit#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After get_building, with a unit_id from its units[] (or the pasted /archive/b-{id}/u-{unit}/ URL), when you need one unit's own rent history, AI rent estimate, features or photos.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=homes-co-jp%2Fget-unit#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=homes-co-jp%2Fget-unit#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "homes-co-jp/get-unit", "building_id": "48701552", "unit_id": "42797315"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('homes-co-jp/get-unit', {'building_id': '48701552', 'unit_id': '42797315'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("homes-co-jp/get-unit", {
  "building_id": "48701552",
  "unit_id": "42797315"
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
	result, err := c.Run(ctx, "homes-co-jp/get-unit", sandbase.Params{
		"building_id": "48701552",
		"unit_id": "42797315",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/homes-co-jp/get-unit` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Unit archive URL, https://www.homes.co.jp/archive/b-{id}/u-{unit}/. Pattern: ^https?://(www\.)?homes\.co\.jp/archive/b-[0-9]+/u-[0-9]+/?.  |
| `unit_id` | string |  | Archive unit id from get_building units[] (the u-{unit} of /archive/b-{id}/u-{unit}/). Pattern: ^[0-9]{1,12}$.  |
| `building_id` | string |  | Archive building id (the b-{id} of /archive/b-{id}/u-{unit}/). Pattern: ^[0-9]{1,12}$.  |

## Details

The LIFULL HOME'S Get Unit API returns detailed archive data for an individual residential unit, including layout specifications, AI-estimated rent ranges, feature amenities, and historical rental listings. It requires either a pair of building_id and unit_id strings or a complete archive unit URL.

### Use cases

- Analyzing historical rent levels and listing periods for an individual apartment unit.
- Evaluating AI-modeled fair rent ranges alongside physical layout and floor level details.
- Extracting unit-level amenity tags, orientations, and photo or floor-plan image URLs.
- Verifying whether a specific archived unit currently has active listings on the market.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/homes-co-jp/get-unit" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"building_id": "48701552", "unit_id": "42797315"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `building_id` | string | No | Archive building id (the b-{id} of /archive/b-{id}/u-{unit}/). Pattern: ^[0-9]{1,12}$. |
| `unit_id` | string | No | Archive unit id from get_building units[] (the u-{unit} of /archive/b-{id}/u-{unit}/). Pattern: ^[0-9]{1,12}$. |
| `url` | string | No | Unit archive URL, https://www.homes.co.jp/archive/b-{id}/u-{unit}/. Pattern: ^https?://(www\.)?homes\.co\.jp/archive/b-[0-9]+/u-[0-9]+/?. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "access": [
    "JR常磐線 / 亀有駅 徒歩10分"
  ],
  "address": "東京都足立区中川1丁目12-1",
  "ai_rent_high_jpy": 86000,
  "ai_rent_low_jpy": 76000,
  "area_m2": 16.02,
  "building_id": "48701552",
  "building_summary": [
    {
      "label": "物件種別",
      "value": "マンション"
    }
  ],
  "building_url": "https://www.homes.co.jp/archive/b-48701552/",
  "built_text": "2026年5月 (築1年)",
  "facing": "西",
  "features": [
    "楽器不可"
  ],
  "floor_text": "2階/4階",
  "has_current_listings": true,
  "images": [
    "https://archive-image.homes.co.jp/v2/resize/3701152/adc9417ca5c054f312f69f248869ee15.jpg?width=640&height=640"
  ],
  "last_updated": "2026/12/15",
  "layout": "1R",
  "name": "フィオーネ亀有 1R 2階",
  "observed_at_ms": 1798476516754,
  "property_type": "マンション",
  "rent_history": {
    "rows": [
      {
        "area_m2": null,
        "floor_text": null,
        "layout": null,
        "period": "2026年5月〜2026年8月",
        "rent_jpy": 86000,
        "rent_text": "8.6万円/月"
      }
    ],
    "total": 1
  },
  "source_url": "https://www.homes.co.jp/archive/b-48701552/u-42797315/",
  "structure": "鉄骨造",
  "unit_id": "42797315",
  "unit_summary": [
    {
      "label": "専有面積",
      "value": "16.02m²"
    }
  ],
  "url": "https://www.homes.co.jp/archive/b-48701552/u-42797315/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `ai_rent_low_jpy` | Lower bound of the unit's AI-estimated rent valuation in Japanese yen. |
| `ai_rent_high_jpy` | Upper bound of the unit's AI-estimated rent valuation in Japanese yen. |
| `area_m2` | Total private floor area of the unit measured in square meters. |
| `floor_text` | String indicating the unit's floor level and the total building floor count. |
| `features[]` | List of condition tags and equipment features available in the unit. |
| `images[]` | Direct URLs to archived photos and floor plan diagrams for the unit. |
| `rent_history.rows[].rent_jpy` | Past listing rent amount in Japanese yen recorded for that historical period. |
| `rent_history.rows[].period` | Date span string showing when the unit was previously advertised for rent. |
| `has_current_listings` | Boolean flag indicating whether active rental listings currently exist for this unit. |

### Notes

- You can query by providing both `building_id` and `unit_id` as numerical strings or by providing a full archive `url` matching `https://www.homes.co.jp/archive/b-{id}/u-{unit}/`.
- Unit IDs can be discovered from the `units[]` list returned by [homes-co-jp/get-building](get-building.md).
- Historical listing fields inside `rent_history.rows[]` such as `area_m2`, `floor_text`, and `layout` may return `null` if they were omitted in the original listing record.
- For active terms and agent details on currently available rentals, use [homes-co-jp/get-rental](get-rental.md).
- Data comes from LIFULL HOME'S and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/homes-co-jp/get-unit.json`](../../../catalog/models/homes-co-jp/get-unit.json) · Store page: https://www.sandbase.ai/model/homes-co-jp/get-unit
