# LIFULL HOME'S Rental Listing Details API: pricing, parameters and code examples

`homes-co-jp/get-rental` · data API · LIFULL HOME'S · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lifull-home-s.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=homes-co-jp%2Fget-rental#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

With a room_hash from get_building's listed_rooms or a pasted https://www.homes.co.jp/chintai/room/{hash}/ URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=homes-co-jp%2Fget-rental#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=homes-co-jp%2Fget-rental#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "homes-co-jp/get-rental", "room_hash": "525fda0da0fb8dbdee1baa858108b7ec044e83ca"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('homes-co-jp/get-rental', {'room_hash': '525fda0da0fb8dbdee1baa858108b7ec044e83ca'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("homes-co-jp/get-rental", {
  "room_hash": "525fda0da0fb8dbdee1baa858108b7ec044e83ca"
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
	result, err := c.Run(ctx, "homes-co-jp/get-rental", sandbase.Params{
		"room_hash": "525fda0da0fb8dbdee1baa858108b7ec044e83ca",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/homes-co-jp/get-rental` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Listing URL, https://www.homes.co.jp/chintai/room/{hash}/. Pattern: ^https?://(www\.)?homes\.co\.jp/chintai/room/[0-9a-f]{40}/?.  |
| `room_hash` | string |  | 40-hex listing id from /chintai/room/{hash}/. Pattern: ^[0-9a-f]{40}$.  |

## Details

This API retrieves detailed data for a single rental listing on LIFULL HOME'S, including pricing, lease terms, amenities, building specs, and broker contacts. It requires either a 40-character hexadecimal listing identifier or the full listing room URL.

### Use cases

- Auditing unit-level rental pricing, management fees, and initial move-in costs.
- Importing unit floor plans, dimensions, and image URLs into internal real estate catalogs.
- Monitoring listing availability status and publication dates for market turnover analysis.
- Cross-referencing broker agency references and licensing codes with national registry records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/homes-co-jp/get-rental" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"room_hash": "525fda0da0fb8dbdee1baa858108b7ec044e83ca"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `room_hash` | string | No | 40-hex listing id from /chintai/room/{hash}/. Pattern: ^[0-9a-f]{40}$. |
| `url` | string | No | Listing URL, https://www.homes.co.jp/chintai/room/{hash}/. Pattern: ^https?://(www\.)?homes\.co\.jp/chintai/room/[0-9a-f]{40}/?. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "access": "JR常磐線 亀有駅 徒歩10分",
  "address": {
    "country": "JP",
    "locality": "足立区",
    "postal_code": "1200002",
    "region": "東京都",
    "street": "中川１丁目"
  },
  "agent_name": "エイブルネットワーク亀有南口店　株式会社マイウェイハウジング",
  "agent_reference": "C03000115-000000000007802-0005",
  "amenities": [
    "角部屋"
  ],
  "archive_building_id": "48701552",
  "availability": "https://schema.org/OutOfStock",
  "building_name": "フィオーネ亀有",
  "built_text": "2026年5月",
  "currency": "JPY",
  "date_modified": "2026-10-20",
  "date_posted": "2026-10-08",
  "description": "JR常磐線 亀有駅 徒歩10分、所在地:東京都足立区中川1丁目の物件詳細ページ。ワンルーム、新築、バス・トイレ別、オートロックのマンションです。LIFULL HOME'S(ライフルホームズ)なら賃貸マンションの検索～比較が簡単！",
  "details": [
    {
      "name": "物件種別",
      "value": "賃貸マンション"
    }
  ],
  "floor_area_m2": 16.02,
  "floor_level": "3階",
  "geo": {
    "latitude": 35.765149505434,
    "longitude": 139.85466116925
  },
  "images": [
    {
      "caption": "外観",
      "url": "https://image.homes.jp/smallimg/image.php?file=http%3A%2F%2Fpro-ans-bucket.s3-ap-northeast-1.amazonaws.com%2Fimg%2FC03000115%2F000001405898%2Fgaikan%2F7_2026..."
    }
  ],
  "layout": "ワンルーム",
  "lease_length": "2年間",
  "listing_number": "0104657-0060409",
  "number_of_rooms": 1,
  "observed_at_ms": 1798476511750,
  "offer_terms": [
    {
      "name": "管理費等",
      "unit": "円/月",
      "value": "3000"
    }
  ],
  "property_type": "賃貸マンション",
  "rent_jpy": 87000,
  "room_hash": "525fda0da0fb8dbdee1baa858108b7ec044e83ca",
  "source_url": "https://www.homes.co.jp/chintai/room/525fda0da0fb8dbdee1baa858108b7ec044e83ca/",
  "structure": "鉄骨造",
  "title": "【ホームズ】フィオーネ亀有[ワンルーム/3階/16.02㎡]の賃貸マンション住宅情報",
  "url": "https://www.homes.co.jp/chintai/room/525fda0da0fb8dbdee1baa858108b7ec044e83ca/",
  "valid_through": "2026-11-02",
  "year_built": 2026
}
```

### Response fields

| Field | Meaning |
|---|---|
| `rent_jpy` | The monthly base rental price expressed as an integer in Japanese Yen. |
| `offer_terms[].name` | The fee or contract term name, such as management fee, deposit, or key money. |
| `offer_terms[].value` | The value or cost associated with the specific term, formatted as a number string or status text. |
| `floor_area_m2` | The total usable floor space of the rental room in square meters. |
| `geo.latitude` | WGS84 latitude coordinate for the property location. |
| `geo.longitude` | WGS84 longitude coordinate for the property location. |
| `amenities[]` | An array of text flags indicating room features, building equipment, and tenant restrictions. |
| `images[].url` | Direct URL pointing to a photograph of the property or interior room. |
| `archive_building_id` | Identifier linking the unit to its persistent building archive record. |

### Notes

- Supply either `room_hash` matching `^[0-9a-f]{40}$` or the complete `url` string matching `^https?://(www\.)?homes\.co\.jp/chintai/room/[0-9a-f]{40}/?`.
- Listings that have ended or been unlisted by the broker will return a not found error.
- Room hashes can be obtained from the `listed_rooms` array in the [homes-co-jp/get-building](get-building.md) endpoint.
- Data comes from LIFULL HOME'S and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/homes-co-jp/get-rental.json`](../../../catalog/models/homes-co-jp/get-rental.json) · Store page: https://www.sandbase.ai/model/homes-co-jp/get-rental
