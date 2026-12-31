# Hongguo Short Drama Series Search API: pricing, parameters and code examples

`hongguo/search` · data API · Hongguo Short Drama · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hongguo-short-drama.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hongguo%2Fsearch#inspect)

**Price:** $0.024 per run in this example (actual price may vary) · **Modes:** sync

Search Hongguo short drama series by keyword and retrieve series metadata, heat scores, episode counts, and engagement figures. Returns 10 deduplicated series per page with pagination support.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.024 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.024)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hongguo%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hongguo%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hongguo/search", "keyword": "重生"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hongguo/search', {'keyword': '重生'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hongguo/search", {
  "keyword": "重生"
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
	result, err := c.Run(ctx, "hongguo/search", sandbase.Params{
		"keyword": "重生",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hongguo/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `exact` | string |  | Pass true for exact counts at the same price; false by default. On search it adds review_count and makes like, bookmark and rating counts exact, taking about 5 to 15 seconds longer. On toplist it makes heat, bookmark,…  |
| `keyword` | string | yes | Search words: a series title, a theme or any keyword, up to 50 characters. On search_suggest it can be just the first characters someone has typed into the search box.  |
| `page_token` | string |  | Page token for search and toplist. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Search pages hold 10 series and chart…  |

## Details

This endpoint returns short drama series from Hongguo matching a text query, with 10 results per page. Each record contains drama identifiers, synopsis, genre tags, platform heat scores, completion status, and bookmark and like metrics. Requests accept a query string, a pagination token, and an optional flag to fetch exact metric counts.

### Use cases

- Track trending themes and plot tropes across short drama series on Hongguo.
- Monitor engagement metrics such as heat scores, bookmarks, and likes for specific drama titles.
- Build searchable catalogs and discovery interfaces for Chinese short-form video dramas.
- Analyze genre distributions and average episode counts for specific drama keywords.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hongguo/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "重生"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | Search words: a series title, a theme or any keyword, up to 50 characters. On search_suggest it can be just the first characters someone has typed into the search box. |
| `exact` | string | No | Pass true for exact counts at the same price; false by default. On search it adds review_count and makes like, bookmark and rating counts exact, taking about 5 to 15 seconds longer. On toplist it makes heat, bookmark, like, share and rating counts exact and adds is_finished, about 3 seconds longer. Without it those counts are the platform's rounded figures, marked with *_estimated. |
| `page_token` | string | No | Page token for search and toplist. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Search pages hold 10 series and chart pages 20, up to 5 pages per chart; each page is one call and the last page has no next_page_token. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "search",
  "count": 10,
  "next_page_token": "pt1.IaR8Peiv2K319sVaiMIUhW_03o8VMCIlTRiKawq74x87_ckv2OGRW4olPIfbAMWG_LxFAC3mBZreim1_EEJOgl05U8KXB8tktX3SRnfOWpKT2N7KGmM7kTohXHFhK2aQZQV6vRNgmicpH495xsSk8Xn4Q...",
  "pagination": {
    "has_more": true,
    "page": 1,
    "stop_reason": null
  },
  "platform": "hongguo",
  "results": [
    {
      "bookmark_count": 17000,
      "bookmark_count_estimated": true,
      "bookmark_count_label": "1.7万收藏",
      "collected_at": "2026-12-27T08:40:00+00:00",
      "cover_url": "https://p3-novel.byteimg.com/novel-pic/77f08829b884b7d153b1f801725fa0e5~tplv-shrink:640:0.image",
      "created_at": "2026-08-10T04:05:03+00:00",
      "description": "沈逸然前世被女友周婉清与奸夫陈昊联手骗光全部积蓄，背负贷款后绝望跳楼，临死前唯有苏念念真心奔赴、拼命挽留。一朝重生回到骗局开端，他假意顺从二人贪欲，步步设下零首付、网贷担保圈套，肆意戏耍贪婪男女，借大佬之手惩治恶人，让渣女奸夫背负千万债务。尘埃落定，他握紧默默守护自己的苏念念，用余生弥补前世亏欠",
      "episode_count": 50,
      "hot_score": 20508921,
      "hot_score_label": "2050万热度",
      "id": "7672249133020761113",
      "is_finished": true,
      "like_count": 23000,
      "like_count_estimated": true,
      "like_count_label": "2.3万点赞",
      "platform": "hongguo",
      "rank": 1,
      "search_total_count": 218,
      "status_label": "全50集",
      "tags": [
        "爱情"
      ],
      "title": "重生后拿回我的一切",
      "url": "https://hongguoduanju.com/detail?series_id=7672249133020761113"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].id` | Unique series identifier on the platform. |
| `results[].title` | Title of the short drama series. |
| `results[].hot_score` | Numeric platform heat value representing audience popularity. |
| `results[].episode_count` | Total count of episodes available in the drama series. |
| `results[].is_finished` | Boolean indicating whether the series has completed its release. |
| `results[].bookmark_count` | Count of user bookmarks, which is rounded by default unless exact mode is enabled. |
| `results[].like_count_estimated` | Boolean indicating whether the like count represents an estimated rounded figure. |
| `results[].search_total_count` | Total number of series matched by the input keyword. |
| `next_page_token` | Pagination token to pass as page_token in the next request. |

### Notes

- The keyword parameter accepts up to 50 characters; if no direct match exists, related series may appear.
- Pass next_page_token from the response into page_token on subsequent calls to retrieve further pages of 10 items each.
- Setting exact to true returns precise like, bookmark, rating, and review figures instead of rounded platform estimates.

### Pricing

$0.024 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hongguo/search.json`](../../../catalog/models/hongguo/search.json) · Store page: https://www.sandbase.ai/model/hongguo/search
