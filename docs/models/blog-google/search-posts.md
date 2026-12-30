# News from Google (blog.google) Search Posts API: pricing, parameters and code examples

`blog-google/search-posts` · data API · News from Google (blog.google) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/news-from-google-blog-google.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=blog-google%2Fsearch-posts#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find a Google announcement when you know words from its headline or topic and roughly when it came out (for example 'Gemini 4 Argon' in October 2026, 'virtual power plant' this week), or to list a product's posts in…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=blog-google%2Fsearch-posts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=blog-google%2Fsearch-posts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "blog-google/search-posts", "q": "Gemini 4 Argon"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('blog-google/search-posts', {'q': 'Gemini 4 Argon'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("blog-google/search-posts", {
  "q": "Gemini 4 Argon"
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
	result, err := c.Run(ctx, "blog-google/search-posts", sandbase.Params{
		"q": "Gemini 4 Argon",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/blog-google/search-posts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string | yes | Words that must all appear in a post's title, summary, URL, topic or author names, e.g. `Gemini 4 Argon`.  |
| `page` | number |  | 1-based listing page to start scanning from; use next_page from the previous call.  |
| `limit` | number |  | Stop scanning after the page where at least this many matches were found, default 20.  |
| `since` | string |  | Only posts published on or after this day (YYYY-MM-DD, UTC). Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `until` | string |  | Only posts published on or before this day (YYYY-MM-DD, UTC, inclusive). Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `locale` | string |  | Edition locale, e.g. en-us (default), de-de, fr-fr, ja-jp, en-in, es-419. Editions other than en-us live under https://blog.google/intl/{locale}/. Pattern: ^[A-Za-z]{2,3}(-[A-Za-z0-9]{2,4})?$.  |
| `section` | string |  | A listing page on blog.google as a URL or path: a section (https://blog.google/products-and-platforms/products/gemini/, old paths such as /technology/ai/ or /threat-analysis-group/ follow their redirects), an author…  |
| `include_short_posts` | boolean |  | Include short posts (brief announcements) alongside articles and collections. Default true.  |

## Details

This API returns blog.google posts matching all words specified in a search query. It outputs metadata for each hit, including the post title, URL, publication time, summary, content type, word count, authors, and topic tags. Requests accept a query string alongside optional filters for date ranges, site sections, locales, and starting page offsets.

### Use cases

- Find a specific product announcement when you only recall words from its headline or topic.
- Search for company updates regarding a specific initiative, such as clean energy or AI safety, within a designated date window.
- Locate posts authored by a specific executive across a given year.
- Track announcements matching key terminology within localized non-US editions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/blog-google/search-posts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"q": "Gemini 4 Argon"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_short_posts` | boolean | No | Include short posts (brief announcements) alongside articles and collections. Default true. |
| `limit` | number | No | Stop scanning after the page where at least this many matches were found, default 20. |
| `locale` | string | No | Edition locale, e.g. en-us (default), de-de, fr-fr, ja-jp, en-in, es-419. Editions other than en-us live under https://blog.google/intl/{locale}/. Pattern: ^[A-Za-z]{2,3}(-[A-Za-z0-9]{2,4})?$. |
| `page` | number | No | 1-based listing page to start scanning from; use next_page from the previous call. |
| `q` | string | Yes | Words that must all appear in a post's title, summary, URL, topic or author names, e.g. `Gemini 4 Argon`. |
| `section` | string | No | A listing page on blog.google as a URL or path: a section (https://blog.google/products-and-platforms/products/gemini/, old paths such as /technology/ai/ or /threat-analysis-group/ follow their redirects), an author page (/authors/sundar-pichai/), an RSS feed (/rss/, /technology/ai/rss/) or an edition front page (/intl/en-in/). Its locale comes from the URL. Pattern: ^(https?:////). |
| `since` | string | No | Only posts published on or after this day (YYYY-MM-DD, UTC). Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `until` | string | No | Only posts published on or before this day (YYYY-MM-DD, UTC, inclusive). Pattern: ^\d{4}-\d{2}-\d{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "complete": false,
  "count": 7,
  "include_short_posts": true,
  "locale": "en-us",
  "next_page": 11,
  "observed_at_ms": 1798441317141,
  "page": 1,
  "q": "Gemini 4 Argon",
  "results": [
    {
      "authors": [
        {
          "name": "Kimberly Fusaro",
          "title": "Contributor"
        }
      ],
      "content_type": "article",
      "image": "https://storage.googleapis.com/gweb-uniblog-publish-prod/original_images/ExamplesofArgon_Hero.png",
      "page_id": 86758,
      "published": "2026-10-27T15:00:00Z",
      "summary": "From deep research to interactive design, here are eight examples of what Gemini 4 Argon, our most intelligent model yet, is capable of.",
      "title": "8 examples of Gemini 4 Argon in action",
      "topics": [
        {
          "name": "Gemini",
          "url": "https://blog.google/products-and-platforms/products/gemini/"
        }
      ],
      "url": "https://blog.google/products-and-platforms/products/gemini/gemini-4-argon-in-action/",
      "word_count": 518
    }
  ],
  "scanned": 500,
  "scanned_through": "2026-08-12T14:00:00Z",
  "section": null,
  "since": null,
  "site_id": 2,
  "source_url": "https://blog.google/api/v2/latest/?site_id=2&paginate=50&cursor=1&fields=page_id%2Cheadline%2Csummary%2Cfull_url%2Cpublished%2Cauthor_list%2Ctag_eyebrows%2Cc...",
  "until": null,
  "window_total": 11703
}
```

### Response fields

| Field | Meaning |
|---|---|
| `complete` | Boolean flag indicating whether the entire requested date window or archive was scanned in this request. |
| `count` | The number of matching posts returned in the results array for this request. |
| `next_page` | The 1-based page index to supply to the page parameter in the next call when complete is false. |
| `results[].title` | The headline of the published post. |
| `results[].url` | The full canonical URL of the article on blog.google. |
| `results[].published` | The publication timestamp in ISO 8601 UTC format (YYYY-MM-DDTHH:MM:SSZ). |
| `results[].summary` | A brief overview or dek summarizing the article. |
| `results[].authors[].name` | The full name of an article author or contributor. |
| `results[].topics[].name` | The label of a topic or category tag associated with the post. |
| `results[].word_count` | The total number of words in the article body. |

### Notes

- Every word in the query parameter q must match within the post's title, summary, URL, topics, or author names (case-insensitive).
- Each call scans up to 10 pages (500 posts maximum) newest first; when complete is false, provide next_page as the page parameter to continue scanning older entries.
- Narrow searches for older content by setting since and until using YYYY-MM-DD UTC format.
- To browse listings sequentially without text matching, use [blog-google/list-posts](list-posts.md), or retrieve a post's full text using [blog-google/get-post](get-post.md).
- Data comes from News from Google (blog.google) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/blog-google/search-posts.json`](../../../catalog/models/blog-google/search-posts.json) · Store page: https://www.sandbase.ai/model/blog-google/search-posts
