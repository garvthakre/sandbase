# カーセンサー Search Listings API: pricing, parameters and code examples

`carsensor/search-listings` · data API · カーセンサー · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/other.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=carsensor%2Fsearch-listings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find used cars for sale in Japan, compare prices for a model, or collect listing ids for get_listing.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=carsensor%2Fsearch-listings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=carsensor%2Fsearch-listings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "carsensor/search-listings"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('carsensor/search-listings', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("carsensor/search-listings", {});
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
	result, err := c.Run(ctx, "carsensor/search-listings", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/carsensor/search-listings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Result page, 1-based; 30 cars per page.  |
| `sort` | string |  | Sort order: recommended (site default), newest (新着順), total_price_* (支払総額), price_* (車両本体価格), year_*, mileage_*.  |
| `maker` | string |  | Two-letter carsensor maker code, e.g. TO (トヨタ), NI (日産), HO (ホンダ), BM (BMW); list_models without a maker lists them. Pattern: ^[A-Za-z0-9]{2}$.  |
| `keyword` | string |  | Free-word search as typed into the site (model names, grades, features), Japanese or Latin, e.g. プリウス, GT-R, ハリアー 4WD.  |
| `year_max` | number |  | Latest first-registration year (年式).  |
| `year_min` | number |  | Earliest first-registration year (年式).  |
| `prefecture` | string |  | Where the car is sold: tokyo, osaka, kanagawa, aichi, hokkaido, fukuoka (any of the 47 prefectures as a romaji slug), a region (kanto, kansai, tokai, tohoku, hokuriku, chugoku, shikoku, kyushu) or the Japanese name…  |
| `model_param` | string |  | carsensor model code from list_models, e.g. TO_S009 (アルファード). With maker set, the short form S009 is accepted. Pattern: ^([A-Za-z0-9]{2}_)?[Ss][0-9]{3}$.  |
| `price_max_yen` | number |  | Maximum vehicle price (車両本体価格) in yen.  |
| `price_min_yen` | number |  | Minimum vehicle price (車両本体価格) in yen.  |
| `mileage_max_km` | number |  | Maximum odometer reading in km.  |

## Details

This API searches used car listings on carsensor.net across Japan and returns matched vehicles alongside aggregate counts. It accepts filters such as free-text keywords, manufacturer and model codes, geographic regions or prefectures, price ranges, registration year spans, and maximum mileage. Each result entry provides key vehicle specifications, pricing details, inspection and warranty status, and dealer information.

### Use cases

- Find used car inventory in specific Japanese prefectures based on make, model, and mileage constraints.
- Track price distributions and total out-the-door costs across comparable vehicle listings in Japan.
- Collect unique listing IDs to retrieve detailed vehicle profiles using the get-listing endpoint.
- Monitor newly added used car inventory by querying sorted listings filtered by registration year.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/carsensor/search-listings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | No | Free-word search as typed into the site (model names, grades, features), Japanese or Latin, e.g. プリウス, GT-R, ハリアー 4WD. |
| `maker` | string | No | Two-letter carsensor maker code, e.g. TO (トヨタ), NI (日産), HO (ホンダ), BM (BMW); list_models without a maker lists them. Pattern: ^[A-Za-z0-9]{2}$. |
| `mileage_max_km` | number | No | Maximum odometer reading in km. |
| `model_param` | string | No | carsensor model code from list_models, e.g. TO_S009 (アルファード). With maker set, the short form S009 is accepted. Pattern: ^([A-Za-z0-9]{2}_)?[Ss][0-9]{3}$. |
| `page` | number | No | Result page, 1-based; 30 cars per page. |
| `prefecture` | string | No | Where the car is sold: tokyo, osaka, kanagawa, aichi, hokkaido, fukuoka (any of the 47 prefectures as a romaji slug), a region (kanto, kansai, tokai, tohoku, hokuriku, chugoku, shikoku, kyushu) or the Japanese name (東京都, 大阪府). |
| `price_max_yen` | number | No | Maximum vehicle price (車両本体価格) in yen. |
| `price_min_yen` | number | No | Minimum vehicle price (車両本体価格) in yen. |
| `sort` | string | No | Sort order: recommended (site default), newest (新着順), total_price_* (支払総額), price_* (車両本体価格), year_*, mileage_*. |
| `year_max` | number | No | Latest first-registration year (年式). |
| `year_min` | number | No | Earliest first-registration year (年式). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "listings": [
    {
      "base_price_yen": 2263000,
      "catch_copy": "ワンオーナー アイサイトX 純正11.6型ナビ フロント/サイド/バックカメラ／全国販売納車OK♪ご遠方などでご来店が難しいお客様もお気軽にご相談下さい！詳しくは0120-45-0770まで！",
      "city": "春日部市",
      "dealer": {
        "name": "カーセブン　春日部店　スバル専門店",
        "review_count": 831,
        "review_score": 4.6,
        "shop_id": "050099006",
        "url": "https://www.carsensor.net/shop/saitama/050099006/"
      },
      "displacement": "1800CC",
      "image_url": "https://ccsrpcma.carsensor.net/CSphoto/bkkn/143/247/U00055143247/U00055143247_001L.JPG",
      "inspection": "2028(R10)年12月",
      "labels": [
        "360°"
      ],
      "listing_id": "AU7591364799",
      "maintenance": "法定整備付",
      "maker": "スバル",
      "mileage_km": 34000,
      "prefecture": "埼玉県",
      "repair_history": "なし",
      "title": "レヴォーグ 1.8 スマート エディション アイサイトX有 4WD ワンオーナー アイサイトX 純正11.6型ナビ フロント/サイド/バックカメラ Bluetooth リヤビークルディテクション シートヒーター パワーシート フルセグ ETC ドライブレコーダー スマートキー",
      "total_price_yen": 2378000,
      "transmission": "フロアMTモード付CVT",
      "url": "https://www.carsensor.net/usedcar/detail/AU7591364799/index.html",
      "warranty": "保証付",
      "year": 2023
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798476125080,
  "query": {
    "keyword": null,
    "maker": null,
    "mileage_max_km": null,
    "model": null,
    "page": 1,
    "prefecture_code": null,
    "price_max_yen": null,
    "price_min_yen": null,
    "sort": "recommended",
    "year_max": null,
    "year_min": null
  },
  "source_url": "https://www.carsensor.net/usedcar/search.php?STID=CS210610",
  "total": 600885
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total count of car listings matching the specified search parameters. |
| `next_page` | Next page number for paginating results, or null if on the last page. |
| `listings[].listing_id` | Unique Carsensor listing identifier for the vehicle. |
| `listings[].title` | Full listing headline including make, model, trim, and prominent accessories. |
| `listings[].base_price_yen` | Base vehicle price in Japanese Yen (excluding additional fees). |
| `listings[].total_price_yen` | Total estimated payment amount in Japanese Yen including standard purchase fees. |
| `listings[].year` | Vehicle first registration year. |
| `listings[].mileage_km` | Odometer reading of the vehicle in kilometers. |
| `listings[].dealer.review_score` | Average customer review score for the listing dealership. |
| `listings[].prefecture` | Prefecture name where the car is physically located and sold. |

### Notes

- Search results return up to 30 cars per page, controlled using the 1-based `page` parameter.
- Look up valid manufacturer codes and model identifiers using [carsensor/list-models](list-models.md) before querying with `maker` or `model_param`.
- Prefectures can be passed as lowercase romaji slugs (e.g., `tokyo`, `osaka`), macro-regions (e.g., `kanto`, `kansai`), or Japanese text (e.g., `東京都`).
- Retrieve comprehensive vehicle records by passing `listings[].listing_id` to [carsensor/get-listing](get-listing.md).
- Data comes from カーセンサー and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/carsensor/search-listings.json`](../../../catalog/models/carsensor/search-listings.json) · Store page: https://www.sandbase.ai/model/carsensor/search-listings
