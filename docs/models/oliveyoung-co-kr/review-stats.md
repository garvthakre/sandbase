# Olive Young Review Stats API: pricing, parameters and code examples

`oliveyoung-co-kr/review-stats` · data API · Olive Young · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/olive-young.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=oliveyoung-co-kr%2Freview-stats#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Ratings and review counts for a goods number without fetching review text.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=oliveyoung-co-kr%2Freview-stats#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=oliveyoung-co-kr%2Freview-stats#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "oliveyoung-co-kr/review-stats", "goods_no": "A000000263510"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('oliveyoung-co-kr/review-stats', {'goods_no': 'A000000263510'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("oliveyoung-co-kr/review-stats", {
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
	result, err := c.Run(ctx, "oliveyoung-co-kr/review-stats", sandbase.Params{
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

Same call via the path form: `POST /v1/api/oliveyoung-co-kr/review-stats` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `goods_no` | string | yes | Pattern: ^[A-Z][0-9]{12}$.  |

## Details

The Olive Young Review Stats API returns aggregated customer feedback metrics for a specific product, including overall review volume, average rating, star rating distribution, and qualitative satisfaction survey breakdowns. It requires a single product identifier formatted as an Olive Young goods number.

### Use cases

- Displaying product rating summaries and review volume on catalog listings without parsing full review text.
- Comparing consumer skin-type suitability and formula feedback across competing skincare products.
- Tracking product rating distributions over time to identify drops in customer satisfaction.
- Filtering catalog items by aggregate review thresholds and average ratings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/oliveyoung-co-kr/review-stats" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"goods_no": "A000000263510"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `goods_no` | string | Yes | Pattern: ^[A-Z][0-9]{12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "average_rating": 4.8,
  "country": "KR",
  "goods_no": "A000000263510",
  "image_url": "https://image.oliveyoung.co.kr/cfimages/cf-goods/uploads/images/thumbnails/10/0000/0026/A00000026351008ko.jpg?l=ko",
  "language": "ko",
  "name": "[1+1/1등썬] 라운드랩 자작나무 수분 선크림 50ml 1+1 기획 (+수분 선세럼 8ml)",
  "observed_at_ms": 1798474109063,
  "rating_distribution": [
    {
      "percentage": 88,
      "rating": 5
    }
  ],
  "review_count": 57488,
  "satisfaction": [
    {
      "answers": [
        {
          "code": "A000000000173",
          "name": "복합성에 좋아요",
          "percentage": 54
        }
      ],
      "question": "피부타입",
      "question_code": "Q000000000058"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `goods_no` | Unique product identifier matching the requested goods number. |
| `average_rating` | Average product rating calculated on a 5-point scale. |
| `review_count` | Total count of reviews submitted for the product. |
| `rating_distribution[].rating` | Star rating tier, typically an integer from 1 to 5. |
| `rating_distribution[].percentage` | Share of total reviews allocated to the corresponding star rating, expressed as an integer percentage. |
| `satisfaction[].question` | Attribute name evaluated in the post-purchase survey, such as skin type compatibility or skin irritation level. |
| `satisfaction[].answers[].name` | Text label describing the specific survey response choice. |
| `satisfaction[].answers[].percentage` | Percentage of survey respondents who selected the given answer option. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the statistics were retrieved. |

### Notes

- The input goods_no parameter must match the pattern of a single capital letter followed by 12 digits (^[A-Z][0-9]{12}$).
- This endpoint provides only aggregate survey and score data; use [oliveyoung-co-kr/reviews](reviews.md) to fetch individual review text, dates, and reviewer profiles.
- Percentage values in rating_distribution and satisfaction arrays are provided as rounded integers and may not always sum to exactly 100.
- Data comes from Olive Young and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/oliveyoung-co-kr/review-stats.json`](../../../catalog/models/oliveyoung-co-kr/review-stats.json) · Store page: https://www.sandbase.ai/model/oliveyoung-co-kr/review-stats
