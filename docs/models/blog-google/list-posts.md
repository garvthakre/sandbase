# News from Google (blog.google) List Posts API: pricing, parameters and code examples

`blog-google/list-posts` · data API · News from Google (blog.google) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/news-from-google-blog-google.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=blog-google%2Flist-posts#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To see what Google announced recently, or since a date, overall, in one product area or section (Gemini, AI, Search, Android, Security), by one author (Sundar Pichai, Demis Hassabis) or in one country edition, or when…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=blog-google%2Flist-posts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=blog-google%2Flist-posts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "blog-google/list-posts"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('blog-google/list-posts', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("blog-google/list-posts", {});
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
	result, err := c.Run(ctx, "blog-google/list-posts", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/blog-google/list-posts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; use next_page from the previous call.  |
| `limit` | number |  | Posts per page, default 20 (the API's maximum is 50).  |
| `since` | string |  | Only posts published on or after this day (YYYY-MM-DD, UTC). Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `until` | string |  | Only posts published on or before this day (YYYY-MM-DD, UTC, inclusive). Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `locale` | string |  | Edition locale, e.g. en-us (default), de-de, fr-fr, ja-jp, en-in, es-419. Editions other than en-us live under https://blog.google/intl/{locale}/. Pattern: ^[A-Za-z]{2,3}(-[A-Za-z0-9]{2,4})?$.  |
| `section` | string |  | A listing page on blog.google as a URL or path: a section (https://blog.google/products-and-platforms/products/gemini/, old paths such as /technology/ai/ or /threat-analysis-group/ follow their redirects), an author…  |
| `include_short_posts` | boolean |  | Include short posts (brief announcements) alongside articles and collections. Default true.  |

## Details

Returns a paginated list of published articles, short posts, and collections from Google's official blog (blog.google), ordered newest first. It accepts optional filters to scope results by section URL, author path, edition locale, date ranges, or post type. Use this endpoint to track company announcements across specific product domains or regions.

### Use cases

- Track recent product announcements and updates in specific sections like Gemini, Android, or Security.
- Monitor posts published by specific Google executives or authors by providing their author page path.
- Retrieve new articles published since a specific date to synchronize an external news archive.
- List regional announcements published on localized editions such as Germany, Japan, or India.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/blog-google/list-posts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_short_posts` | boolean | No | Include short posts (brief announcements) alongside articles and collections. Default true. |
| `limit` | number | No | Posts per page, default 20 (the API's maximum is 50). |
| `locale` | string | No | Edition locale, e.g. en-us (default), de-de, fr-fr, ja-jp, en-in, es-419. Editions other than en-us live under https://blog.google/intl/{locale}/. Pattern: ^[A-Za-z]{2,3}(-[A-Za-z0-9]{2,4})?$. |
| `page` | number | No | 1-based page; use next_page from the previous call. |
| `section` | string | No | A listing page on blog.google as a URL or path: a section (https://blog.google/products-and-platforms/products/gemini/, old paths such as /technology/ai/ or /threat-analysis-group/ follow their redirects), an author page (/authors/sundar-pichai/), an RSS feed (/rss/, /technology/ai/rss/) or an edition front page (/intl/en-in/). Its locale comes from the URL. Pattern: ^(https?:////). |
| `since` | string | No | Only posts published on or after this day (YYYY-MM-DD, UTC). Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `until` | string | No | Only posts published on or before this day (YYYY-MM-DD, UTC, inclusive). Pattern: ^\d{4}-\d{2}-\d{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "author_ids": null,
  "count": 20,
  "include_short_posts": true,
  "limit": 20,
  "locale": "en-us",
  "next_page": 2,
  "observed_at_ms": 1798441315064,
  "page": 1,
  "posts": [
    {
      "authors": [
        {
          "name": "Shinji Okuyama",
          "title": "Japan Country Manager"
        }
      ],
      "content_type": "article",
      "image": "https://storage.googleapis.com/gweb-uniblog-publish-prod/original_images/Creativity_EOY_Blog_Hero_Social.jpg",
      "page_id": 87456,
      "published": "2026-12-23T02:00:00Z",
      "summary": "How we partnered with Japan’s creative community to explore generative AI, while building responsibly and respecting creators.",
      "title": "How we’re partnering with Japan’s creative community to build AI responsibly",
      "topics": [
        {
          "name": "Google in Asia",
          "url": "https://blog.google/company-news/inside-google/around-the-globe/google-asia/"
        }
      ],
      "url": "https://blog.google/company-news/inside-google/around-the-globe/google-asia/japan-creative-community-ai-responsible-2026/",
      "word_count": 423
    }
  ],
  "section": null,
  "since": null,
  "site_id": 2,
  "sitespace_id": null,
  "source_url": "https://blog.google/api/v2/latest/?site_id=2&paginate=20&cursor=1&fields=page_id%2Cheadline%2Csummary%2Cfull_url%2Cpublished%2Cauthor_list%2Ctag_eyebrows%2Cc...",
  "tags": null,
  "total": 11703,
  "until": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of posts returned in the current page. |
| `next_page` | The 1-based page number to fetch in the subsequent request, or null if there are no more pages. |
| `posts[].page_id` | The unique numeric identifier for the blog post. |
| `posts[].title` | The headline of the post as plain text. |
| `posts[].published` | The publication date and time formatted as an ISO 8601 UTC timestamp. |
| `posts[].content_type` | The format classification of the entry, such as 'article' or 'short_post'. |
| `posts[].authors[].name` | The full name of the author or team attributed to the post. |
| `posts[].topics[].url` | The absolute URL pointing to the section or tag archive on blog.google. |
| `posts[].word_count` | The total number of words in the post body, which is 0 for short posts. |
| `total` | The total number of posts matching the query across all pages. |

### Notes

- Results can be bounded by publication date using `since` and `until` parameters formatted as YYYY-MM-DD in UTC.
- Pagination is 1-based using `page`, with a default `limit` of 20 posts and an upper maximum of 50 per request.
- To retrieve the full HTML body and details of an individual entry, pass `posts[].page_id` or `posts[].url` to [blog-google/get-post](get-post.md).
- Data comes from News from Google (blog.google) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/blog-google/list-posts.json`](../../../catalog/models/blog-google/list-posts.json) · Store page: https://www.sandbase.ai/model/blog-google/list-posts
