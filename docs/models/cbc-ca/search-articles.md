# CBC News Search Articles API: pricing, parameters and code examples

`cbc-ca/search-articles` · data API · CBC News · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cbc-news.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cbc-ca%2Fsearch-articles#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find CBC stories by keyword, optionally within a section, then call get_article with a hit's source_id for the full text.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cbc-ca%2Fsearch-articles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cbc-ca%2Fsearch-articles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cbc-ca/search-articles", "query": "Edmonton budget"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cbc-ca/search-articles', {'query': 'Edmonton budget'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cbc-ca/search-articles", {
  "query": "Edmonton budget"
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
	result, err := c.Run(ctx, "cbc-ca/search-articles", sandbase.Params{
		"query": "Edmonton budget",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cbc-ca/search-articles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page of 10 hits. Pass the `next_cursor` of the previous call to continue.  |
| `sort` | string |  | `relevance` (default) or `newest` (the search page's Most recent).  |
| `media` | string |  | `video` restricts hits to video content.  |
| `query` | string | yes | Search keywords, for example `Edmonton budget`.  |
| `section` | string |  | Site section as offered by the search page. `all` (default) searches every section.  |

## Details

This API searches CBC News articles, videos, and media items by keyword across cbc.ca sections. It requires a search query string and supports optional filters for site section, media format, and sorting order. Results are returned in pages of 10 items containing metadata, summaries, and unique article identifiers.

### Use cases

- Search for historical and breaking coverage on specific municipal, provincial, or federal topics.
- Retrieve article `source_id` keys to fetch complete body text and details via get-article.
- Filter CBC search results specifically for video broadcast segments using keywords.
- Discover topical reporting within specific regional desks such as Edmonton or Calgary.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cbc-ca/search-articles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Edmonton budget"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `media` | string | No | `video` restricts hits to video content. |
| `page` | number | No | 1-based page of 10 hits. Pass the `next_cursor` of the previous call to continue. |
| `query` | string | Yes | Search keywords, for example `Edmonton budget`. |
| `section` | string | No | Site section as offered by the search page. `all` (default) searches every section. |
| `sort` | string | No | `relevance` (default) or `newest` (the search page's Most recent). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "keymatches": [
    {
      "title": "Edmonton - CBC News",
      "url": "https://www.cbc.ca/news/canada/edmonton"
    }
  ],
  "media": "all",
  "observed_at_ms": 1798472980659,
  "page": 1,
  "page_size": 10,
  "query": "Edmonton budget",
  "results": [
    {
      "authors": [],
      "category_names": [
        "News"
      ],
      "category_slugs": [
        "news"
      ],
      "content_area": "news",
      "content_type": "story",
      "description": "Edmonton homeowners could be facing a 10.9 per cent property tax increase if council accepts the recommendations of city manager Al Maurer.",
      "image_url": "https://i.cbc.ca/1.470050.1712091385!/fileImage/httpImage/image.jpg_gen/derivatives/16x9_1180/default-headline-image-news.jpg?im=",
      "published_at": "2007-11-08T19:25:04.000Z",
      "published_at_ms": 1194549904000,
      "region": "edmonton",
      "source_id": "1.633085",
      "subsection": "regions",
      "title": "Draft Edmonton budget proposes hefty tax hike",
      "updated_at": "2007-11-08T19:13:06.000Z",
      "updated_at_ms": 1194549186000,
      "url": "https://www.cbc.ca/news/canada/edmonton/draft-edmonton-budget-proposes-hefty-tax-hike-1.633085"
    }
  ],
  "section": null,
  "sort": "relevance",
  "source_url": "https://www.cbc.ca/search?q=Edmonton+budget&section=all&sortOrder=relevance&media=all",
  "total_count": 750
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of search results returned in the current response page. |
| `total_count` | The total number of search items matching the query in the CBC search index. |
| `results[].source_id` | CBC's internal dotted identifier for the content item, used to fetch the full article. |
| `results[].title` | The headline of the article or media item. |
| `results[].description` | A short summary or opening excerpt of the content. |
| `results[].content_type` | The format of the content item, such as `story` or `video`. |
| `results[].published_at` | The initial publication timestamp in RFC 3339 UTC format. |
| `results[].region` | The regional bureau or coverage market assigned to the story, such as `edmonton`. |
| `results[].url` | The canonical web URL of the story on cbc.ca. |
| `keymatches[]` | List of curated top links or portal landing pages associated with the query term. |

### Notes

- Results are paginated in fixed increments of 10 items using the 1-based `page` parameter.
- Pass the `source_id` value from a result item to [cbc-ca/get-article](get-article.md) to retrieve full article body content.
- This endpoint does not accept date range parameters; use [cbc-ca/list-articles](list-articles.md) to filter stories by section, region, and date range.
- Data comes from CBC News and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cbc-ca/search-articles.json`](../../../catalog/models/cbc-ca/search-articles.json) · Store page: https://www.sandbase.ai/model/cbc-ca/search-articles
