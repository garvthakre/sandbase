# CBC News Article Listings API: pricing, parameters and code examples

`cbc-ca/list-articles` · data API · CBC News · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cbc-news.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cbc-ca%2Flist-articles#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse a section or region, optionally within a date range (for example everything CBC Edmonton published last week).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cbc-ca%2Flist-articles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cbc-ca%2Flist-articles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cbc-ca/list-articles", "category_slugs": ["edmonton"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cbc-ca/list-articles', {'category_slugs': ['edmonton']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cbc-ca/list-articles", {
  "category_slugs": [
    "edmonton"
  ]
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
	result, err := c.Run(ctx, "cbc-ca/list-articles", sandbase.Params{
		"category_slugs": []any{"edmonton"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cbc-ca/list-articles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `to` | string |  | Latest post date, YYYY-MM-DD, inclusive through 23:59:59 UTC. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `from` | string |  | Earliest post date, YYYY-MM-DD, inclusive from 00:00 UTC. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `page` | number |  | 1-based page. Pass the `next_cursor` of the previous call to continue.  |
| `sort` | string |  | Newest first by post time (default) or by last-change time.  |
| `types` | array |  | Content types to include. Defaults to stories only.  |
| `page_size` | number |  | Page size.  |
| `category_slugs` | array | yes | CBC category slugs, for example ["edmonton"] or ["politics"]. Items in any of them are listed.  |

## Details

This API lists article and media metadata published under one or more CBC News categories or regional sections, such as politics, world, or edmonton. It accepts an array of category slugs along with optional UTC date filters, pagination parameters, and content type filters. Results are ordered newest first, returning titles, summary decks, URLs, and publication timestamps without full article body text.

### Use cases

- Fetch recent news headlines and summaries for a specific geographic region like Edmonton or Calgary.
- Monitor newly published political stories across defined calendar date windows.
- Collect article URLs and IDs to retrieve full story text using [cbc-ca/get-article](get-article.md).
- Filter CBC regional feeds specifically for video or story content types.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cbc-ca/list-articles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category_slugs": ["edmonton"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_slugs` | array<string> | Yes | CBC category slugs, for example ["edmonton"] or ["politics"]. Items in any of them are listed. |
| `from` | string | No | Earliest post date, YYYY-MM-DD, inclusive from 00:00 UTC. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `page` | number | No | 1-based page. Pass the `next_cursor` of the previous call to continue. |
| `page_size` | number | No | Page size. |
| `sort` | string | No | Newest first by post time (default) or by last-change time. |
| `to` | string | No | Latest post date, YYYY-MM-DD, inclusive through 23:59:59 UTC. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `types` | array<string> | No | Content types to include. Defaults to stories only. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category_ids": [
    46
  ],
  "category_slugs": [
    "edmonton"
  ],
  "count": 20,
  "filters_applied": "types=[story], categoryIds=[46], inlineOptions=[], referencedItemsInlineOptions=[], orderBy=published_at DESC",
  "from": null,
  "items": [
    {
      "categories": [
        {
          "id": 20,
          "name": "News",
          "path": "News",
          "slug": "news"
        }
      ],
      "contains_audio": false,
      "contains_photogallery": false,
      "contains_video": true,
      "deck": "Alberta's official Opposition leader says U.S.  midterm rebuke of Republicans gives him hope",
      "description": "With less than a year before  runs in his first provincial general election, the Alberta NDP leader says he is confident in the party's strategy to defeat th...",
      "flag": null,
      "id": 7456345,
      "image_url": "https://i.cbc.ca/ais/bf01630e-9f20-4720-be16-cac7a67a1eea,1796939421309/full/max/0/default.jpg?im=Crop%2Crect%3D%280%2C0%2C1920%2C1080%29%3BResize%3D%28620%29",
      "media_duration_s": null,
      "published_at": "2026-12-28T12:00:00.000Z",
      "published_at_ms": 1798459200000,
      "show": null,
      "source_id": "9.7456345",
      "title": "Q&A with NDP Leader Naheed Nenshi: On rural support, nasty politics and winning the 2027 election",
      "type": "story",
      "updated_at": "2026-12-28T12:00:00.000Z",
      "updated_at_ms": 1798459200000,
      "url": "https://www.cbc.ca/news/canada/edmonton/naheed-nenshi-interview-alberta-2027-provincial-election-9.7456345"
    }
  ],
  "observed_at_ms": 1798476415561,
  "page": 1,
  "page_size": 20,
  "sort": "published",
  "source_url": "https://www.cbc.ca/aggregate_api/v1/items?categorySlugs=edmonton&types=story&sort=-publishedAt&pageSize=20&page=1",
  "to": null,
  "types": [
    "story"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category_slugs[]` | String category slugs applied to filter the feed, such as 'edmonton'. |
| `count` | Integer count of items returned in the current response page. |
| `items[].id` | Unique integer identifier for the content item. |
| `items[].title` | Headline title of the article or media item. |
| `items[].deck` | Short summary or sub-headline text displayed below the title. |
| `items[].url` | Canonical web URL for the story on cbc.ca. |
| `items[].published_at` | Initial publication timestamp formatted as an ISO 8601 UTC string. |
| `items[].contains_video` | Boolean flag indicating whether the item includes embedded video content. |
| `items[].categories[].slug` | Category path identifier assigned to the item, matching section paths like 'news', 'canada', or 'edmonton'. |
| `page` | Current 1-based page number returned in the response. |

### Notes

- Category slugs can be identified via [cbc-ca/search-articles](search-articles.md), resolved with [cbc-ca/lookup-region](lookup-region.md), or extracted from cbc.ca section URLs.
- Date filters `from` and `to` require the `YYYY-MM-DD` format and operate inclusively against UTC calendar days.
- To retrieve the full article body text, pass the returned item URL or ID to [cbc-ca/get-article](get-article.md).
- Unrecognized category slugs return a `not_found` error rather than matching the general site feed.
- Data comes from CBC News and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cbc-ca/list-articles.json`](../../../catalog/models/cbc-ca/list-articles.json) · Store page: https://www.sandbase.ai/model/cbc-ca/list-articles
