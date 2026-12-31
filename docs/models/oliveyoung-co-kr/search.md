# Olive Young Product Search API: pricing, parameters and code examples

`oliveyoung-co-kr/search` · data API · Olive Young · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/olive-young.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=oliveyoung-co-kr%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find goods numbers for product, reviews and review_stats.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=oliveyoung-co-kr%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=oliveyoung-co-kr%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "oliveyoung-co-kr/search", "query": "토너"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('oliveyoung-co-kr/search', {'query': '토너'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("oliveyoung-co-kr/search", {
  "query": "토너"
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
	result, err := c.Run(ctx, "oliveyoung-co-kr/search", sandbase.Params{
		"query": "토너",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/oliveyoung-co-kr/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; the upstream offset is (page-1)*page_size. The output's next_page / continuation gives the next value.  |
| `sort` | string |  | Sort order as offered by the search page: popular (인기순, WEIGHT/DESC,RANK/DESC), sales (판매순), price_asc/price_desc (낮은/높은 가격순), reviews (리뷰 많은 순), discount (할인율순), newest (신상품순).  |
| `query` | string | yes | Search keyword, usually Korean (e.g. 선크림, 토너); sent raw in UTF-8 as the site does.  |
| `page_size` | number |  | Items per page (listnum). The site uses 24.  |
| `brand_code` | string |  | Online brand code from search_filters brands[] or a product's brand.code (brandCheck). Pattern: ^A[0-9]{6}$.  |
| `category_id` | string |  | Search category facet id from search_filters: an 11-digit middle category (cateId) or a 15-digit sub category (cateId2, whose first 11 digits are its parent). Pattern: ^[0-9]{11}([0-9]{4})?$.  |

## Details

This API performs keyword-based product searches against the Olive Young Korean storefront. It returns a paginated list of product cards containing identifiers, brand metadata, prices in KRW, discounts, review counts, ratings, and stock status. Requests require a search keyword and support optional category, brand, pagination, and sorting filters.

### Use cases

- Discover product identifiers (goods_no) to fetch complete item specifications or review data.
- Track search rank positions for specific cosmetic brands or Korean skincare keywords over time.
- Monitor competitor pricing, active discounts, and stock availability across search queries.
- Analyze review counts and average ratings across top-ranking products in a product category.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/oliveyoung-co-kr/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "토너"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `brand_code` | string | No | Online brand code from search_filters brands[] or a product's brand.code (brandCheck). Pattern: ^A[0-9]{6}$. |
| `category_id` | string | No | Search category facet id from search_filters: an 11-digit middle category (cateId) or a 15-digit sub category (cateId2, whose first 11 digits are its parent). Pattern: ^[0-9]{11}([0-9]{4})?$. |
| `page` | number | No | 1-based page; the upstream offset is (page-1)*page_size. The output's next_page / continuation gives the next value. |
| `page_size` | number | No | Items per page (listnum). The site uses 24. |
| `query` | string | Yes | Search keyword, usually Korean (e.g. 선크림, 토너); sent raw in UTF-8 as the site does. |
| `sort` | string | No | Sort order as offered by the search page: popular (인기순, WEIGHT/DESC,RANK/DESC), sales (판매순), price_asc/price_desc (낮은/높은 가격순), reviews (리뷰 많은 순), discount (할인율순), newest (신상품순). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 24,
  "country": "KR",
  "currency": "KRW",
  "items": [
    {
      "barcode": "8809962546432",
      "base_price_krw": 29800,
      "brand": {
        "code": "A002756",
        "name": "라운드랩",
        "name_en": "Round Lab"
      },
      "category": {
        "detail_id": "1000001000100130001",
        "detail_name": "스킨/토너",
        "display_id": "1000001000100130001",
        "display_name": "스킨/토너",
        "large_id": "1000001",
        "large_name": "뷰티",
        "mid_id": "10000010001",
        "mid_name": "스킨케어",
        "small_id": "100000100010013",
        "small_name": "스킨/토너"
      },
      "discounted": true,
      "flags": {
        "adult_only": false,
        "best": true,
        "coupon": false,
        "downloadable_coupon": false,
        "free_delivery": false,
        "gift": false,
        "quick_delivery": true,
        "today_special": false
      },
      "goods_no": "A000001005354",
      "image_url": "https://image.oliveyoung.co.kr/cfimages/cf-goods/uploads/images/thumbnails/10/0000/0100/A00000100535402ko.png?l=ko",
      "max_price_krw": 29800,
      "min_price_krw": 29800,
      "name": "[7년수상/국민토너] 라운드랩 1025 독도 토너 500ml 어워즈 한정기획 (+토너 200ml +드롭세럼 20ml)",
      "option_count": 1,
      "original_price_krw": 45000,
      "price_krw": 29800,
      "rating_score": 9.6,
      "representative_item_no": "001",
      "review_count": 41753,
      "sold_out": false,
      "sold_out_code": "N",
      "url": "https://www.oliveyoung.co.kr/store/goods/getGoodsDetail.do?goodsNo=A000001005354"
    }
  ],
  "language": "ko",
  "next_page": 2,
  "observed_at_ms": 1798474109682,
  "page": 1,
  "page_size": 24,
  "query": "토너",
  "sort": "popular",
  "total_count": 633
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of products matching the search query and active filters. |
| `items[].goods_no` | Unique Olive Young product identifier string. |
| `items[].brand.code` | Unique brand identifier code starting with an 'A' followed by six digits. |
| `items[].price_krw` | Current displayed selling price in South Korean Won (KRW). |
| `items[].original_price_krw` | Original catalog price in KRW before discounts are applied. |
| `items[].discounted` | Boolean flag indicating whether the item is discounted below its original price. |
| `items[].rating_score` | Customer satisfaction score evaluated on a 10-point decimal scale. |
| `items[].review_count` | Total number of user-submitted reviews for the product. |
| `items[].sold_out` | Boolean flag indicating whether the item is currently out of stock. |

### Notes

- Search terms are standard UTF-8 strings and usually expect Korean text (such as 토너 or 선크림).
- Pagination uses 1-based indexing via `page` and `page_size` (defaulting to 24), and the response returns `next_page` for traversal.
- Valid facet IDs for `brand_code` and `category_id` can be retrieved in advance using [oliveyoung-co-kr/search-filters](search-filters.md).
- Product IDs extracted from `items[].goods_no` can be passed into [oliveyoung-co-kr/product](product.md) or [oliveyoung-co-kr/reviews](reviews.md).
- Data comes from Olive Young and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/oliveyoung-co-kr/search.json`](../../../catalog/models/oliveyoung-co-kr/search.json) · Store page: https://www.sandbase.ai/model/oliveyoung-co-kr/search
