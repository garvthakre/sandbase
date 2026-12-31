# Naver Blog Posts API: pricing, parameters and code examples

`naver/blog-list-blog-posts` · data API · Naver · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/naver.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=naver%2Fblog-list-blog-posts#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a blog_id and want its recent posts or a category's posts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=naver%2Fblog-list-blog-posts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=naver%2Fblog-list-blog-posts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "naver/blog-list-blog-posts", "blog_id": "just_do_it2023"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('naver/blog-list-blog-posts', {'blog_id': 'just_do_it2023'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("naver/blog-list-blog-posts", {
  "blog_id": "just_do_it2023"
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
	result, err := c.Run(ctx, "naver/blog-list-blog-posts", sandbase.Params{
		"blog_id": "just_do_it2023",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/naver/blog-list-blog-posts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `blog_id` | string | yes | Pattern: ^[A-Za-z0-9_.-]{1,64}$.  |
| `item_count` | number |  | Item count.  |
| `category_no` | number |  | Category number from get_blog; 0 = all posts.  |

## Details

This API returns a paginated list of public posts for a specified Naver blog, sorted newest first. It requires a valid blog ID and supports optional filtering by category number as well as page controls. Each entry provides high-level post metadata, excerpts, thumbnail links, and engagement counts.

### Use cases

- Collecting a feed of recent posts published by a target Naver blogger.
- Obtaining log numbers to look up full post contents with other endpoints.
- Filtering and archiving posts published under a specific blog category.
- Monitoring post engagement metrics such as comment, sympathy, and share counts over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/naver/blog-list-blog-posts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"blog_id": "just_do_it2023"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `blog_id` | string | Yes | Pattern: ^[A-Za-z0-9_.-]{1,64}$. |
| `category_no` | number | No | Category number from get_blog; 0 = all posts. |
| `item_count` | number | No | Item count. |
| `page` | number | No | Page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "blog_id": "just_do_it2023",
  "category_name": "전체글",
  "category_no": 0,
  "item_count": 24,
  "next_page": 2,
  "observed_at_ms": 1798333131037,
  "page": 1,
  "posts": [
    {
      "blog_no": 27253103,
      "category_name": "영화이야기",
      "category_no": 3,
      "comment_count": 21,
      "has_product": false,
      "is_market_post": false,
      "log_no": "224531351808",
      "published_at": "2026-12-26T03:43:42.682Z",
      "published_at_ms": 1798256622682,
      "share_count": 1,
      "snippet": "감독 데이비드 핀처 각본 쿠엔틴 타란티노 출연 브래드 피트, 엘리자베스 데비키, 스콧 칸, 칼라 구기노, 야히아 압둘마틴 2세 장르 범죄, 액션, 드라마, 코미디 러닝타임 143분 등급 청소년 관람불가 개봉 2026.12.09. (IMAX 한정 개봉) 공개 2026.12.23. 유...",
      "sympathy_count": 46,
      "thumbnail_count": 32,
      "thumbnail_url": "https://mblogthumb-phinf.pstatic.net/MjAyNjEyMjVfMTc4/MDAxNzk4MTMwMDM5ODE5.r9r8cSpPiUxlDaKNYJjG9tF7kGUj-wWxvWW-kZPBEyog.l0h7J5iX_1FoyrZg49KXVQRIPqxvOy03uwR6o...",
      "title": "영화 <클리프 부스의 더 뻔뻔한 모험> 줄거리 결말 쿠키 해석 평점, 뻔뻔하지만 든든한 할리우드의 수호자",
      "url": "https://blog.naver.com/just_do_it2023/224531351808"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `next_page` | The index of the subsequent page of posts, or null if no further pages exist. |
| `posts[].log_no` | Unique post identifier represented as a numeric string, used to fetch full post details. |
| `posts[].title` | Headline title of the post. |
| `posts[].snippet` | Text excerpt taken from the beginning of the post. |
| `posts[].published_at` | Publication timestamp in ISO 8601 UTC format. |
| `posts[].comment_count` | Total count of public comments submitted on the post. |
| `posts[].sympathy_count` | Total count of sympathy reactions (likes) on the post. |
| `posts[].share_count` | Total number of times the post has been shared. |
| `posts[].category_no` | Numeric ID of the specific blog category where the post is filed. |
| `posts[].url` | Canonical web URL pointing directly to the public post. |

### Notes

- The blog_id parameter must be an alphanumeric string (including underscores, dots, or hyphens) between 1 and 64 characters.
- Set category_no to 0 to return posts from all categories, or retrieve specific category IDs using [naver/blog-get-blog](blog-get-blog.md).
- Pagination is handled via page and item_count, with next_page reflecting the next available batch.
- Pass the posts[].log_no value into [naver/blog-get-post](blog-get-post.md) to fetch the complete article body.
- Data comes from Naver Blog and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/naver/blog-list-blog-posts.json`](../../../catalog/models/naver/blog-list-blog-posts.json) · Store page: https://www.sandbase.ai/model/naver/blog-list-blog-posts
