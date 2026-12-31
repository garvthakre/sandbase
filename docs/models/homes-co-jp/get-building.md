# LIFULL HOME'S Building Details API: pricing, parameters and code examples

`homes-co-jp/get-building` · data API · LIFULL HOME'S · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lifull-home-s.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=homes-co-jp%2Fget-building#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_buildings, with the building_id (or the pasted /archive/b-{id}/ URL).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=homes-co-jp%2Fget-building#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=homes-co-jp%2Fget-building#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "homes-co-jp/get-building", "building_id": "48701552"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('homes-co-jp/get-building', {'building_id': '48701552'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("homes-co-jp/get-building", {
  "building_id": "48701552"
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
	result, err := c.Run(ctx, "homes-co-jp/get-building", sandbase.Params{
		"building_id": "48701552",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/homes-co-jp/get-building` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Building archive URL, https://www.homes.co.jp/archive/b-{id}/ (sub-pages of the building are accepted and reduced to the building). Pattern: ^https?://(www\.)?homes\.co\.jp/archive/b-[0-9]+/?.  |
| `building_id` | string |  | Archive building id from search_buildings (the b-{id} of /archive/b-{id}/). Pattern: ^[0-9]{1,12}$.  |

## Details

Returns profile and archive data for a single building from LIFULL HOME'S, including structural specifications, current rental listings, past listing history, and unit-level AI rent estimates. The endpoint accepts either a numeric building identifier or a LIFULL HOME'S building archive URL. Use it to evaluate building-wide rental metrics and retrieve specific unit or listing identifiers.

### Use cases

- Lookup active rental units and their pricing terms within a specific building.
- Analyze historical rental rates and listing periods across different floor layouts in a property.
- Retrieve AI-estimated rent ranges for all registered units in an apartment complex.
- Extract building structural attributes such as construction year, building type, and total unit count.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/homes-co-jp/get-building" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"building_id": "48701552"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `building_id` | string | No | Archive building id from search_buildings (the b-{id} of /archive/b-{id}/). Pattern: ^[0-9]{1,12}$. |
| `url` | string | No | Building archive URL, https://www.homes.co.jp/archive/b-{id}/ (sub-pages of the building are accepted and reduced to the building). Pattern: ^https?://(www\.)?homes\.co\.jp/archive/b-[0-9]+/?. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "access": [
    "JR常磐線 / 亀有駅 徒歩10分"
  ],
  "address": "東京都足立区中川1丁目12-1",
  "building_features": [
    "楽器不可"
  ],
  "building_id": "48701552",
  "built_text": "2026年5月 (築1年)",
  "date_modified": "2026-12-15T02:21:53+09:00",
  "date_published": "2026-05-08T18:26:12+09:00",
  "floors_text": "地上4階",
  "has_current_listings": true,
  "images": [
    "https://archive-image.homes.co.jp/v2/resize/156988/28265dd868c52567ff8bb3d679744fc8.jpg"
  ],
  "last_updated": "2026/12/15",
  "listed_room_count": 1,
  "listed_rooms": [
    {
      "area_m2": 16.1,
      "deposit_text": "無",
      "facing": "西",
      "floor_text": "1階",
      "key_money_text": "無",
      "layout": "ワンルーム",
      "management_fee_text": "3,000円",
      "photo_count": 30,
      "rent_jpy": 86000,
      "room_hash": "76eb8ca9bdd82734dcaa24d0f5e28d88fc99d39e",
      "url": "https://www.homes.co.jp/chintai/room/76eb8ca9bdd82734dcaa24d0f5e28d88fc99d39e/"
    }
  ],
  "name": "フィオーネ亀有",
  "observed_at_ms": 1798476505850,
  "price_range": {
    "currency": "JPY",
    "high_jpy": 88000,
    "low_jpy": 80000
  },
  "property_type": "マンション",
  "rent_history": {
    "rows": [
      {
        "area_m2": 16.02,
        "floor_text": "1階",
        "layout": "1R",
        "period": "2026年5月〜2026年11月",
        "rent_jpy": 85000,
        "rent_text": "8.5万円"
      }
    ],
    "total": 13
  },
  "source_url": "https://www.homes.co.jp/archive/b-48701552/",
  "structure": "鉄骨造",
  "summary": [
    {
      "label": "物件種別",
      "value": "マンション"
    }
  ],
  "total_units_text": "11戸",
  "units": [
    {
      "ai_rent_high_jpy": 86000,
      "ai_rent_low_jpy": 76000,
      "area_m2": 16.04,
      "facing": "西",
      "floor_text": "4階",
      "layout": "1R",
      "unit_id": "42797321",
      "url": "https://www.homes.co.jp/archive/b-48701552/u-42797321/"
    }
  ],
  "url": "https://www.homes.co.jp/archive/b-48701552/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `building_id` | The unique numerical identifier for the building archive entry. |
| `access[]` | Array of transit route strings with station names and walking durations in minutes. |
| `price_range.high_jpy` | The maximum price in Japanese Yen observed across the building's current listings. |
| `listed_rooms[].room_hash` | Unique alphanumeric hash identifying an active rental listing, used to look up full listing terms. |
| `listed_rooms[].rent_jpy` | The monthly base rental fee for an active room in Japanese Yen. |
| `rent_history.total` | The total count of historical rent listings recorded for the property. |
| `rent_history.rows[].period` | The date range when the historical listing was actively published on the site. |
| `units[].unit_id` | The unique numerical identifier for a specific unit within the building. |
| `units[].ai_rent_low_jpy` | The lower bound of the AI-estimated monthly rent in Japanese Yen for the unit. |
| `units[].ai_rent_high_jpy` | The upper bound of the AI-estimated monthly rent in Japanese Yen for the unit. |

### Notes

- Supply either `building_id` as a 1 to 12 digit string (found via [homes-co-jp/search-buildings](search-buildings.md)) or the full `url` pointing to `homes.co.jp/archive/b-{id}/`.
- Detailed terms for active rooms can be fetched through [homes-co-jp/get-rental](get-rental.md) using the `room_hash` string from `listed_rooms`.
- Specific unit profiles can be inspected through [homes-co-jp/get-unit](get-unit.md) using the corresponding `unit_id` from the `units` array.
- Data comes from LIFULL HOME'S and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/homes-co-jp/get-building.json`](../../../catalog/models/homes-co-jp/get-building.json) · Store page: https://www.sandbase.ai/model/homes-co-jp/get-building
