# Naver Blog Details API: pricing, parameters and code examples

`naver/blog-get-blog` · data API · Naver · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/naver.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=naver%2Fblog-get-blog#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a blog_id and need the blog's identity, size or category numbers for list_blog_posts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=naver%2Fblog-get-blog#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=naver%2Fblog-get-blog#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "naver/blog-get-blog", "blog_id": "just_do_it2023"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('naver/blog-get-blog', {'blog_id': 'just_do_it2023'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("naver/blog-get-blog", {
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
	result, err := c.Run(ctx, "naver/blog-get-blog", sandbase.Params{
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

Same call via the path form: `POST /v1/api/naver/blog-get-blog` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `blog_id` | string | yes | Pattern: ^[A-Za-z0-9_.-]{1,64}$.  |

## Details

This API retrieves profile metadata and the full category tree for a single Naver blog. It requires a valid `blog_id` string as input. The returned data includes subscriber metrics, daily and total visitor counts, verification badges, and individual category post counts.

### Use cases

- Retrieve category identifiers (`category_no`) to fetch specific post lists using the post listing endpoint.
- Inspect total and daily visitor metrics alongside subscriber counts to evaluate a blog's readership size.
- Display author details including the blog name, nickname, profile image URL, and cover image URL.
- Verify whether a creator has official platform recognition via boolean flags like `is_official_blog` and `is_power_blog`.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/naver/blog-get-blog" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"blog_id": "just_do_it2023"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `blog_id` | string | Yes | Pattern: ^[A-Za-z0-9_.-]{1,64}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "blog_id": "just_do_it2023",
  "blog_name": "은사자의 SEE:네마",
  "blog_no": 27253103,
  "categories": [
    {
      "category_no": 2,
      "directory_seq": 6,
      "is_open": true,
      "name": "영화를 보다",
      "parent_category_no": null,
      "post_count": 629
    }
  ],
  "cover_image_url": "https://mblogthumb-phinf.pstatic.net/MjAyNDExMDNfNTUg/MDAxNzMwNjM4MjY1Mzg2.MpnesWdOciXrH7gPCGFHp3MtOvt71KQOOCzer9uLBy4g.ortJy4PwQLR7tYHJRgDcQPPNIv_pG6GpEwwt7...",
  "day_visitor_count": 581,
  "directory_name": "영화",
  "display_nickname": "은사자(just_do_it2023)",
  "is_naver_mate": false,
  "is_official_blog": false,
  "is_power_blog": false,
  "mobile_url": "https://m.blog.naver.com/just_do_it2023",
  "nickname": "은사자",
  "observed_at_ms": 1798333412885,
  "profile_image_url": "https://blogpfthumb-phinf.pstatic.net/MjAyNDExMDNfMTA1/MDAxNzMwNjM4MjY1MTI3.sf9Wsl4BtJgbcrKK-DZu3nsA0vdW1rUaDlCgGbNpdTMg.5X7fLyChk5BMLRsCkBQLkBiKrta_RQ1l11cq...",
  "subscriber_count": 3867,
  "total_visitor_count": 1024314,
  "url": "https://blog.naver.com/just_do_it2023"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `blog_id` | The unique string identifier of the Naver blog. |
| `blog_no` | The internal numeric identifier assigned to the blog. |
| `subscriber_count` | The total number of accounts subscribed to the blog. |
| `day_visitor_count` | The number of visitors recorded for the current day. |
| `total_visitor_count` | The cumulative all-time visitor count for the blog. |
| `categories[].category_no` | The unique integer ID for the category, used for filtering posts. |
| `categories[].parent_category_no` | The integer ID of the parent category, or null if it is a root-level category. |
| `categories[].post_count` | The total count of published posts within this category. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the profile data was recorded. |

### Notes

- The `blog_id` parameter must match the regex pattern `^[A-Za-z0-9_.-]{1,64}$`.
- Top-level categories have a `parent_category_no` of `null`, while subcategories point to their parent's `category_no`.
- Use the returned `category_no` values with [naver/blog-list-blog-posts](blog-list-blog-posts.md) to fetch posts restricted to a specific category.
- Data comes from Naver Blog and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/naver/blog-get-blog.json`](../../../catalog/models/naver/blog-get-blog.json) · Store page: https://www.sandbase.ai/model/naver/blog-get-blog
