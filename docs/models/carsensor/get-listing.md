# カーセンサー Listing Details API: pricing, parameters and code examples

`carsensor/get-listing` · data API · カーセンサー · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/other.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=carsensor%2Fget-listing#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_listings, with a listing_id or a pasted /usedcar/detail/{id}/ URL, for full details or the dealer's address and contact number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=carsensor%2Fget-listing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=carsensor%2Fget-listing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "carsensor/get-listing", "listing_id": "AU7591364799"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('carsensor/get-listing', {'listing_id': 'AU7591364799'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("carsensor/get-listing", {
  "listing_id": "AU7591364799"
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
	result, err := c.Run(ctx, "carsensor/get-listing", sandbase.Params{
		"listing_id": "AU7591364799",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/carsensor/get-listing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Listing URL, https://www.carsensor.net/usedcar/detail/{id}/index.html. Pattern: ^https?://(www\.)?carsensor\.net/usedcar/detail/[A-Za-z]{2}[0-9]+.  |
| `listing_id` | string |  | carsensor listing id, e.g. AU7463446789 (from search_listings). Pattern: ^[A-Za-z]{2}[0-9]{6,14}$.  |
| `newest_of_model` | string |  | Read the most recently published listing of this model code (e.g. TO_S009) instead of a fixed id. Pattern: ^[A-Za-z0-9]{2}_[Ss][0-9]{3}$.  |

## Details

Returns complete details for a single used-car listing on carsensor.net, including vehicle specifications, condition details, inspection records, pricing, and selling dealer contact information. Requests accept a listing ID, a direct listing detail URL, or a model code to fetch that model's most recently published entry.

### Use cases

- Retrieve dealer contact phone numbers and physical addresses after discovering listings via search.
- Extract full technical specifications and original new-car catalog data for price comparison engines.
- Track condition indicators like inspection validity, repair history, and warranty coverage for vehicle valuations.
- Inspect the newest inventory entry for a specific car model without maintaining previous listing identifiers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/carsensor/get-listing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"listing_id": "AU7591364799"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `listing_id` | string | No | carsensor listing id, e.g. AU7463446789 (from search_listings). Pattern: ^[A-Za-z]{2}[0-9]{6,14}$. |
| `newest_of_model` | string | No | Read the most recently published listing of this model code (e.g. TO_S009) instead of a fixed id. Pattern: ^[A-Za-z0-9]{2}_[Ss][0-9]{3}$. |
| `url` | string | No | Listing URL, https://www.carsensor.net/usedcar/detail/{id}/index.html. Pattern: ^https?://(www\.)?carsensor\.net/usedcar/detail/[A-Za-z]{2}[0-9]+. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "base_price_yen": 2263000,
  "basic_specs": {
    "エンジン種別": "ガソリン",
    "ドア数": "5",
    "ハンドル": "右",
    "ボディタイプ": "ステーションワゴン",
    "ミッション": "フロアMTモード付CVT",
    "乗車定員": "5名",
    "排気量": "1800cc",
    "色": "マグネタイトグレー・メタリック",
    "車台末尾番号": "551",
    "駆動方式": "4WD"
  },
  "body_type": "ステーションワゴン",
  "color": "マグネタイトグレー・メタリック",
  "condition": {
    "エコカー減税対象車": "－",
    "キャンピングカー": "－",
    "リサイクル料": "リ済込",
    "レンタカーアップ": "－",
    "ワンオーナー": "◯",
    "保証": "保証付：販売店保証 保証期間：1ヵ月 保証距離：1,000km保証費用は本体価格に含まれています。詳細については、販売店にご確認ください。部分保証になります。納車日より１ヶ月または１０００ｋｍまで保証保証費用は本体価格に含まれています。詳細については、販売店にご確認ください。無料部分保証付、別途有償保証有 詳しい...",
    "修復歴": "なし",
    "定期点検記録簿": "－",
    "展示・試乗車": "－",
    "年式(初度登録年)": "2023(R05)",
    "新車物件": "－",
    "正規輸入車": "－",
    "法定整備": "法定整備付法定12ヶ月点検整備付※商用車は6ヶ月点検整備付法定点検整備１２ヶ月（２４ヶ月）点検を実施をし、点検記録簿が発行されます。更に充実整備をご希望される方は、A・Bプランをお勧めいたします。 アフターサービスについて問い合わせる",
    "登録（届出）済未使用車": "－",
    "禁煙車": "－",
    "福祉車両": "－",
    "走行距離": "3.4万km",
    "車検": "2028(R10)年12月"
  },
  "dealer": {
    "address": "埼玉県春日部市永沼１８１３－１",
    "business_hours": "09:30～19:00（年中無休）",
    "name": "カーセブン 春日部店 スバル専門店",
    "phone": "0078-6002-782915",
    "shop_id": "050099006",
    "stock_url": "https://www.carsensor.net/shop/saitama/050099006/stocklist/",
    "url": "https://www.carsensor.net/shop/saitama/050099006/"
  },
  "description": "ワンオーナー アイサイトX 純正11.6型ナビ フロント/サイド/バックカメラ／全国販売納車OK♪ご遠方などでご来店が難しいお客様もお気軽にご相談下さい！詳しくは0120-45-0770まで！",
  "displacement": "1800cc",
  "drive": "4WD",
  "equipment": [
    "パワステ"
  ],
  "expenses_yen": 115000,
  "fuel": "ガソリン",
  "grade": "1.8 スマート エディション アイサイトX有 4WD ワンオーナー アイサイトX 純正11.6型ナビ フロント/サイド/バックカメラ Bluetooth リヤビークルディテクション シートヒーター パワーシート フルセグ ETC ドライブレコーダー スマートキー （マグネタイトグレー・メタリック）",
  "image_url": "https://ccsrpcma.carsensor.net/CSphoto/bkkn/143/247/U00055143247/U00055143247_001L.JPG",
  "inspection": "2028(R10)年12月",
  "legal_maintenance": "付き",
  "listing_id": "AU7591364799",
  "maker": "スバル",
  "mileage_km": 34000,
  "model": "レヴォーグ",
  "monthly_loan_yen": 23700,
  "new_car_specs": {
    "10.15燃費": "－",
    "JC08燃費": "16.5（km/L）",
    "WLTC燃費": "13.6（km/L） └市街地：10（km/L） └郊外：14.5（km/L） └高速：15.3（km/L）",
    "シート列数": "2",
    "ホイールベース": "2670mm",
    "使用燃料": "レギュラー",
    "室内": "1900×1515×1205(mm)(全長×全幅×全高)",
    "最小回転半径": "5.5m",
    "発売年月": "23(R05)/07",
    "車両重量": "－/－/1570(kg)(AT/MT/CVT)",
    "車体寸法": "4755×1795×1500(mm)(全長×全幅×全高)",
    "駆動方式": "四輪駆動(4WD)"
  },
  "observed_at_ms": 1798478627100,
  "photo_count": 74,
  "prefecture": "埼玉県",
  "quality_rating": "4.5",
  "repair_history": "なし",
  "title": "スバル レヴォーグ 1.8 スマート エディション アイサイトX有 4WD　ワンオーナー　アイサイトX　純正11.6型ナビ　フロント/サイド/バックカメラ　Bluetooth　リヤビークルディテクション　シートヒーター　パワーシート　フルセグ　ETC　ドライブレコーダー　スマートキー",
  "total_price_yen": 2378000,
  "transmission": "フロアMTモード付CVT",
  "url": "https://www.carsensor.net/usedcar/detail/AU7591364799/index.html",
  "warranty": "付き/1ヵ月/1,000km",
  "year": 2023
}
```

### Response fields

| Field | Meaning |
|---|---|
| `listing_id` | Unique carsensor identifier for the vehicle listing. |
| `total_price_yen` | Total drive-away price (支払総額) in Japanese Yen, including standard fees and taxes. |
| `base_price_yen` | Base vehicle sticker price (車両本体価格) in Japanese Yen before additional expenses. |
| `mileage_km` | Total odometer distance traveled by the vehicle, expressed as an integer in kilometers. |
| `quality_rating` | Official Carsensor evaluation quality score as a decimal string, such as 4.5. |
| `equipment[]` | Individual vehicle features, safety packages, and accessory equipment names in Japanese. |
| `dealer.phone` | Inquiry telephone number used to contact the listing dealership. |
| `dealer.stock_url` | Web URL linking to the selling dealer's current inventory inventory list on carsensor.net. |
| `basic_specs` | Key-value mapping of standard operational specifications like drive type, displacement, and body type. |
| `new_car_specs` | Key-value mapping of the vehicle's original factory catalog specifications, such as dimensions and fuel economy ratings. |

### Notes

- Obtain valid `listing_id` values by querying [carsensor/search-listings](search-listings.md).
- Pass `newest_of_model` with a standard model code (e.g., `TO_S009`) discovered via [carsensor/list-models](list-models.md) to bypass static IDs and inspect recent inventory.
- If a vehicle has been sold or the listing has been taken down, the endpoint returns a not-found status.
- Data comes from カーセンサー and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/carsensor/get-listing.json`](../../../catalog/models/carsensor/get-listing.json) · Store page: https://www.sandbase.ai/model/carsensor/get-listing
