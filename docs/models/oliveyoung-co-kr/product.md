# Olive Young Product API: pricing, parameters and code examples

`oliveyoung-co-kr/product` · data API · Olive Young · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/olive-young.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=oliveyoung-co-kr%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search, or when given an oliveyoung.co.kr product URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=oliveyoung-co-kr%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=oliveyoung-co-kr%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "oliveyoung-co-kr/product", "goods_no": "A000000263510"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('oliveyoung-co-kr/product', {'goods_no': 'A000000263510'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("oliveyoung-co-kr/product", {
  "goods_no": "A000000263510"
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
	result, err := c.Run(ctx, "oliveyoung-co-kr/product", sandbase.Params{
		"goods_no": "A000000263510",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/oliveyoung-co-kr/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A www or m.oliveyoung.co.kr getGoodsDetail.do URL carrying goodsNo=. Exactly one of goods_no or url.  |
| `goods_no` | string |  | Goods number such as A000000263510 or B000000134744 (goodsNo in detail URLs, GOODS_NO in search). Pattern: ^[A-Z][0-9]{12}$.  |
| `include_ingredients` | boolean |  | Also fetch the product information disclosure (ingredients, usage, manufacturer, country of origin).  |

## Details

Retrieves comprehensive details for a single Olive Young product using either a goods number or a product detail page URL. The response includes core product metadata, pricing in KRW, active promotions, variant options with barcodes, inventory status, category hierarchies, and product images. It can also optionally return regulatory disclosure details, including the complete ingredient list.

### Use cases

- Fetch product pricing, active promotions, and sold-out flags after querying the search API.
- Extract the full cosmetic ingredient list and regulatory disclosures for product formulation analysis.
- Track variant-level stock availability, barcodes, and unit pricing across product options.
- Parse product imagery, category taxonomy, and brand details directly from Olive Young URLs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/oliveyoung-co-kr/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"goods_no": "A000000263510"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `goods_no` | string | No | Goods number such as A000000263510 or B000000134744 (goodsNo in detail URLs, GOODS_NO in search). Pattern: ^[A-Z][0-9]{12}$. |
| `include_ingredients` | boolean | No | Also fetch the product information disclosure (ingredients, usage, manufacturer, country of origin). |
| `url` | string | No | A www or m.oliveyoung.co.kr getGoodsDetail.do URL carrying goodsNo=. Exactly one of goods_no or url. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brand": {
    "code": "A002756",
    "internal_code": "3697",
    "name": "라운드랩",
    "name_en": "Round Lab"
  },
  "country": "KR",
  "currency": "KRW",
  "dates": {
    "display_end": "2999-12-31T23:59:59",
    "display_start": "2026-12-06T00:00:00",
    "modified": "2026-12-04T11:30:55",
    "registered": "2026-07-29T12:28:02"
  },
  "delivery": {
    "free": false,
    "lead_time_days": 3,
    "today_delivery": true,
    "type_code": "10"
  },
  "display_category": {
    "leaf_id": "1000001001100060001",
    "leaf_name": "선크림",
    "lower_id": "100000100110006",
    "lower_name": "선크림",
    "middle_id": "10000010011",
    "middle_name": "선케어",
    "upper_id": "1000001",
    "upper_name": "뷰티"
  },
  "displayable": true,
  "flags": {
    "adult_certification": false,
    "dermo": false,
    "gift_box": false,
    "harmful_goods": false,
    "health_goods": false,
    "liquor": false,
    "new_goods": false,
    "premium_brand": false,
    "underage_sales": true
  },
  "goods_no": "A000000263510",
  "images": [
    "https://image.oliveyoung.co.kr/cfimages/cf-goods/uploads/images/thumbnails/10/0000/0026/A00000026351008ko.jpg?l=ko"
  ],
  "information": [
    {
      "items": [
        {
          "label": "내용물의 용량 또는 중량",
          "value": "[본품] 자작나무 수분 선크림 50ml + 50ml+[구성품] 자작나무 수분 선세럼 8ml"
        }
      ],
      "section": "화장품"
    }
  ],
  "ingredients": "[자작나무 수분 선크림 50ml]\n정제수, 다이부틸아디페이트, 프로판다이올, 디에칠아미노하이드록시벤조일헥실벤조에이트, 폴리메틸실세스퀴옥세인, 에칠헥실트리아존, 나이아신아마이드, 메칠렌비스-벤조트리아졸릴테트라메칠부틸페놀, 코코-카프릴레이트/카프레이트, 카프릴릴메티콘, 디에칠헥실부타미...",
  "language": "ko",
  "max_benefit_price_krw": 24500,
  "multiple_options": false,
  "name": "[1+1/1등썬] 라운드랩 자작나무 수분 선크림 50ml 1+1 기획 (+수분 선세럼 8ml)",
  "observed_at_ms": 1798477280493,
  "options": [
    {
      "barcode": "8809962545756",
      "discount_applied": true,
      "image_url": null,
      "max_benefit_price_krw": 24500,
      "name": "",
      "option_no": "001",
      "regular_price_krw": 25000,
      "representative": true,
      "reservation": false,
      "sale_price_krw": 24500,
      "sold_out": true,
      "today_delivery": true,
      "unit_price": {
        "price_krw": 2450,
        "unit": "10",
        "unit_name": "ml"
      }
    }
  ],
  "orderable": {
    "maximum_quantity": 999,
    "minimum_quantity": 1
  },
  "promotion": {
    "amount_krw": 500,
    "end": "2027-01-31T23:59:59",
    "full_name": "세일 (26.11.29 ~ 27.01.31)",
    "id": "P000001668902",
    "name": "세일",
    "start": "2026-11-29T00:00:00",
    "type": "P601",
    "unit": "fixed",
    "value": 500
  },
  "regular_price_krw": 25000,
  "sale_price_krw": 24500,
  "saleable": true,
  "short_name": null,
  "sold_out": true,
  "standard_category": {
    "lower_id": "010401",
    "lower_name": "선블록",
    "middle_id": "0104",
    "middle_name": "선케어",
    "upper_id": "01",
    "upper_name": "기초화장품"
  },
  "status": {
    "code": "20",
    "name": "정상"
  },
  "supplier": {
    "code": "C18475",
    "name": "서린컴퍼니(주)"
  },
  "url": "https://www.oliveyoung.co.kr/store/goods/getGoodsDetail.do?goodsNo=A000000263510"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `goods_no` | Unique product identifier matching the format of one uppercase letter followed by 12 digits. |
| `brand` | Korean and English names and internal identifier codes for the product brand. |
| `regular_price_krw` | Base regular listing price of the product in South Korean Won (KRW). |
| `sale_price_krw` | Discounted purchase price in South Korean Won (KRW) after applying active promotions. |
| `sold_out` | Boolean flag indicating whether the product is currently out of stock. |
| `images[]` | List of direct image URLs showing product packaging and thumbnails. |
| `ingredients` | Full text ingredient declaration provided in Korean. |
| `options[]` | Array of purchasable product variants detailing barcode, stock status, option pricing, and unit measurements. |
| `promotion` | Active promotional campaign details, including discount value, start time, and end time in ISO 8601 format. |
| `standard_category` | Standard internal category classification mapping upper, middle, and lower category IDs and names. |

### Notes

- Requests require exactly one of either `goods_no` (matching `^[A-Z][0-9]{12}$`) or a valid `url` containing a `goodsNo=` parameter.
- The `include_ingredients` flag defaults to `true` and controls whether the `information` table and `ingredients` string are retrieved.
- An invalid or unknown goods number results in a not found response.
- To discover product identifiers, query the catalog using [oliveyoung-co-kr/search](search.md), or fetch user feedback using [oliveyoung-co-kr/reviews](reviews.md).
- Data comes from Olive Young and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/oliveyoung-co-kr/product.json`](../../../catalog/models/oliveyoung-co-kr/product.json) · Store page: https://www.sandbase.ai/model/oliveyoung-co-kr/product
