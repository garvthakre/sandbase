# Olive Young Reviews API: pricing, parameters and code examples

`oliveyoung-co-kr/reviews` · data API · Olive Young · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/olive-young.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=oliveyoung-co-kr%2Freviews#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Review text for a goods number from search or product.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=oliveyoung-co-kr%2Freviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=oliveyoung-co-kr%2Freviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "oliveyoung-co-kr/reviews", "goods_no": "A000000263510"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('oliveyoung-co-kr/reviews', {'goods_no': 'A000000263510'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("oliveyoung-co-kr/reviews", {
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
	result, err := c.Run(ctx, "oliveyoung-co-kr/reviews", sandbase.Params{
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

Same call via the path form: `POST /v1/api/oliveyoung-co-kr/reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `size` | number |  | Reviews requested per page (before de-duplication).  |
| `cursor` | string |  | next_cursor from the previous page (page:cursorId:cursorScore). Pattern: ^[0-9]{1,6}:[0-9]{1,12}:[0-9]{1,10}(\.[0-9]{1,4})?$.  |
| `goods_no` | string | yes | Pattern: ^[A-Z][0-9]{12}$.  |

## Details

This API retrieves customer reviews for a specified Olive Young product ID, sorted by usefulness score. It provides detailed review entries including text content, numerical ratings, media links, and reviewer demographic profiles like skin types and concerns. Requests require a product identifier and support cursor-based pagination to traverse pages.

### Use cases

- Analyze customer feedback and sentiment for specific cosmetics or skincare items.
- Display user ratings, review texts, and photo attachments on external product detail pages.
- Correlate product satisfaction scores against specific reviewer skin types and skin concerns.
- Track customer repurchase rates and long-term usage claims across product editions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/oliveyoung-co-kr/reviews" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"goods_no": "A000000263510"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor from the previous page (page:cursorId:cursorScore). Pattern: ^[0-9]{1,6}:[0-9]{1,12}:[0-9]{1,10}(\.[0-9]{1,4})?$. |
| `goods_no` | string | Yes | Pattern: ^[A-Z][0-9]{12}$. |
| `size` | number | No | Reviews requested per page (before de-duplication). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "country": "KR",
  "goods_no": "A000000263510",
  "has_next": true,
  "language": "ko",
  "next_cursor": "1:70860344:558",
  "observed_at_ms": 1798474108188,
  "page": 0,
  "reviews": [
    {
      "content": "* 선크림 항상 열심히 챙겨바르는데\r\n자작나무 선크림 좋아서 재구매하고 있어요!!\r\n\r\n* 유기자차 선크림이고 발림성이 좋아서\r\n건성피부인저도 바르는데 부담없어서 좋아요!!\r\n\r\n* 백탁도 없고 외출시간길 때 덧발라도\r\n밀림없어서 좋습니다!!",
      "created_date": "2026.12.01",
      "has_photo": true,
      "id": 71355042,
      "month_over_use": true,
      "month_use": false,
      "photos": [
        "https://image.oliveyoung.co.kr/uploads/images/gdasEditor/2026/12/01/dbb57430cb7d4111b24bc954436f680c1796089439152.png"
      ],
      "product": {
        "barcode": "8809962545756",
        "goods_no": "A000000263510",
        "item_no": "001",
        "name": "[1+1/1등썬] 라운드랩 자작나무 수분 선크림 50ml 1+1 기획 (+수분 선세럼 8ml)",
        "option_name": ""
      },
      "recommend_count": 3,
      "repurchase": false,
      "review_type": "NORMAL",
      "reviewer": {
        "nickname": "lulululalalah",
        "rank": 5,
        "skin_tone": "B05",
        "skin_troubles": [
          "C01"
        ],
        "skin_type": "A02",
        "top_reviewer": true
      },
      "score": 5,
      "useful_point": 1620
    }
  ],
  "sort": "USEFUL_SCORE_DESC"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `has_next` | Indicates whether additional pages of reviews are available. |
| `next_cursor` | Cursor token in page:cursorId:cursorScore format to pass into the subsequent request. |
| `reviews[].content` | Full text body of the customer review. |
| `reviews[].score` | Product rating assigned by the reviewer on an integer scale from 1 to 5. |
| `reviews[].created_date` | Publication date of the review formatted as YYYY.MM.DD. |
| `reviews[].photos[]` | Direct URLs to images uploaded by the reviewer. |
| `reviews[].repurchase` | Boolean flag indicating whether the reviewer marked this purchase as a repeat order. |
| `reviews[].reviewer.skin_type` | Categorical code representing the reviewer's self-reported skin type. |
| `reviews[].reviewer.skin_troubles[]` | Array of categorical codes representing specific skin concerns reported by the reviewer. |
| `reviews[].useful_point` | Numerical score reflecting the community usefulness calculation used for ordering results. |

### Notes

- The goods_no parameter must be an uppercase letter followed by 12 digits (such as A000000263510), which can be obtained via [oliveyoung-co-kr/search](search.md) or [oliveyoung-co-kr/product](product.md).
- Pagination uses the next_cursor value returned in the response rather than numeric offset pages; pass this value to the cursor field in subsequent requests when has_next is true.
- Duplicate review IDs that occasionally appear within upstream pages are automatically removed before the response list is assembled.
- To retrieve overall review totals and rating distributions without paginating reviews, use [oliveyoung-co-kr/review-stats](review-stats.md).
- Data comes from Olive Young and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/oliveyoung-co-kr/reviews.json`](../../../catalog/models/oliveyoung-co-kr/reviews.json) · Store page: https://www.sandbase.ai/model/oliveyoung-co-kr/reviews
