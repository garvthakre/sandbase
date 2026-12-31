# Jmty Classifieds Search API: pricing, parameters and code examples

`jmty-jp/search` · data API · Jmty · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/jmty.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=jmty-jp%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find used items people sell or give away locally in Japan (bicycles, furniture, appliances); then call listing for photos, full description and handover options.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=jmty-jp%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=jmty-jp%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "jmty-jp/search", "query": "自転車"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('jmty-jp/search', {'query': '自転車'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("jmty-jp/search", {
  "query": "自転車"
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
	result, err := c.Run(ctx, "jmty-jp/search", sandbase.Params{
		"query": "自転車",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/jmty-jp/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Result page (50 per page).  |
| `query` | string | yes | Keyword in Japanese or Latin text, e.g. 自転車 or ロードバイク.  |
| `category` | string |  | Category slug: fur 家具 (furniture), ele 家電 (appliances), bic 自転車 (bicycles), auto 車のパーツ (car parts), bik バイク (motorbikes), inc 楽器 (instruments), tic チケット (tickets), hom 生活雑貨 (household), kid 子供用品 (kids), toy おもちゃ…  |
| `price_max` | number |  | Maximum price in yen; 0 finds give-aways only.  |
| `price_min` | number |  | Minimum price in yen.  |
| `prefecture` | string |  | Romaji prefecture slug as in jmty.jp/{prefecture}/ (tokyo, osaka, ...). Omit for nationwide.  |

## Details

The Jmty Search API searches secondhand and giveaway listings from Jmty across Japan or within a specific prefecture. It accepts a search query along with optional filters for category, price range, and prefecture, returning up to 50 matching items per page. Each result includes basic product details, pricing in Japanese yen, location identifiers, and thumbnail images.

### Use cases

- Locate free or low-cost furniture and home appliances available for local pickup in a specific prefecture.
- Monitor newly posted bicycle listings across Japan matching specific keywords like road bikes or electric models.
- Aggregate local classified prices to evaluate secondhand resale values in regional Japanese markets.
- Find listing IDs and URLs to feed downstream queries for detailed listing descriptions and contact options.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/jmty-jp/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "自転車"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Category slug: fur 家具 (furniture), ele 家電 (appliances), bic 自転車 (bicycles), auto 車のパーツ (car parts), bik バイク (motorbikes), inc 楽器 (instruments), tic チケット (tickets), hom 生活雑貨 (household), kid 子供用品 (kids), toy おもちゃ (toys/games), pcp パソコン (computers), mob 携帯電話/スマホ (phones), boo 本/CD/DVD, clo 服/ファッション (clothing), sab 靴/バッグ (shoes/bags), cos コスメ/ヘルスケア (cosmetics/health), spo スポーツ (sports), food 食品, adl お酒 (alcohol), oth その他 (other). |
| `page` | number | No | Result page (50 per page). |
| `prefecture` | string | No | Romaji prefecture slug as in jmty.jp/{prefecture}/ (tokyo, osaka, ...). Omit for nationwide. |
| `price_max` | number | No | Maximum price in yen; 0 finds give-aways only. |
| `price_min` | number | No | Minimum price in yen. |
| `query` | string | Yes | Keyword in Japanese or Latin text, e.g. 自転車 or ロードバイク. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": null,
  "count": 50,
  "country": "JP",
  "currency": "JPY",
  "listings": [
    {
      "category": "bic",
      "city": "春日部市",
      "created_date": "2026-12-29",
      "description_snippet": "折りたたみ自転車\nパールホワイト\n20インチ\n高炭素鋼…",
      "favorites": 0,
      "genre": "折りたたみ自転車",
      "id": "1u7f6k",
      "is_free": false,
      "labels": [],
      "prefecture": "saitama",
      "prefecture_name": "埼玉",
      "price": 10000,
      "price_label": "10,000円",
      "station": "南桜井駅",
      "thumbnail_url": "https://cdn.jmty.jp/articles/images/6b3284e23c3b32042599647f/thumb_m_1798472930479.jpg",
      "title": "【売】折りたたみ自転車20インチ",
      "updated_date": null,
      "url": "https://jmty.jp/saitama/sale-bic/article-1u7f6k"
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798473188551,
  "page": 1,
  "prefecture": null,
  "price_max": null,
  "price_min": null,
  "query": "自転車",
  "source_url": "https://jmty.jp/all/sale?keyword=%E8%87%AA%E8%BB%A2%E8%BB%8A",
  "total": 816420
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | The total number of listings matching the search query and filters. |
| `next_page` | The page number for the next page of results, or null if no further pages exist. |
| `listings[].id` | The unique alphanumeric identifier for the Jmty listing. |
| `listings[].title` | The headline title of the listing in Japanese text. |
| `listings[].price` | The asking price of the item as an integer in Japanese yen (0 indicates free). |
| `listings[].is_free` | Boolean flag indicating whether the item is being given away for free. |
| `listings[].prefecture` | The romaji slug of the prefecture where the item is located (such as tokyo or saitama). |
| `listings[].station` | The nearest train station specified by the seller, or null if not provided. |
| `listings[].created_date` | The date when the listing was originally created, formatted as YYYY-MM-DD. |
| `listings[].thumbnail_url` | The direct URL to the primary preview image of the listing. |

### Notes

- Results return up to 50 items per page; advance through records using the `page` query parameter.
- Prefecture filters use lowercase romaji slugs (e.g., `tokyo`, `osaka`), and category filters require predefined three-letter slugs such as `fur` (furniture) or `ele` (appliances).
- Setting `price_max` to `0` restricts results strictly to items listed as free giveaways.
- To retrieve full seller details, additional photos, and handover conditions, pass the `listings[].id` to the [jmty-jp/listing](listing.md) endpoint.
- Data comes from Jmty and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/jmty-jp/search.json`](../../../catalog/models/jmty-jp/search.json) · Store page: https://www.sandbase.ai/model/jmty-jp/search
