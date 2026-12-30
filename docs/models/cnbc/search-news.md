# CNBC Search News API: pricing, parameters and code examples

`cnbc/search-news` · data API · CNBC · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cnbc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cnbc%2Fsearch-news#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search CNBC articles and videos by keyword query and format. Retrieve titles, summaries, post dates, authors, section metadata, and asset IDs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cnbc%2Fsearch-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cnbc%2Fsearch-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cnbc/search-news", "query": "trump stock purchases"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cnbc/search-news', {'query': 'trump stock purchases'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cnbc/search-news", {
  "query": "trump stock purchases"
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
	result, err := c.Run(ctx, "cnbc/search-news", sandbase.Params{
		"query": "trump stock purchases",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cnbc/search-news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Sort.  |
| `query` | string | yes | Search terms.  |
| `format` | string |  | Queryly `formats` facet, e.g. Articles, Video, CNBC Pro, Special Reports, Press Release, Slideshow, Investing Club. Prefix with ! to exclude (e.g. '!Press Release'). Pattern: ^!?[A-Za-z0-9 ]{1,40}$.  |
| `offset` | number |  | Result offset; use next_offset from the previous page.  |
| `page_size` | number |  | Page size.  |

## Details

This API performs full-text searches across CNBC articles, video content, and Pro stories using keyword queries. It returns matching records with titles, summaries, publish dates, authors, section metadata, and asset identifiers. You can filter results by content format and page through them using offset parameters.

### Use cases

- Find news stories and analyses covering specific companies, tickers, or executive actions.
- Track published reporting by topic to extract content asset IDs for downstream full-text retrieval.
- Filter search results strictly to video content or exclude press releases using format parameters.
- Monitor historical coverage trends and publication counts across different content categories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cnbc/search-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "trump stock purchases"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `format` | string | No | Queryly `formats` facet, e.g. Articles, Video, CNBC Pro, Special Reports, Press Release, Slideshow, Investing Club. Prefix with ! to exclude (e.g. '!Press Release'). Pattern: ^!?[A-Za-z0-9 ]{1,40}$. |
| `offset` | number | No | Result offset; use next_offset from the previous page. |
| `page_size` | number | No | Page size. |
| `query` | string | Yes | Search terms. |
| `sort` | string | No | Sort. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "format": null,
  "formats": [
    {
      "count": 2654,
      "key": "Articles"
    }
  ],
  "next_offset": 10,
  "observed_at_ms": 1798437226661,
  "offset": 0,
  "page_size": 10,
  "query": "trump stock purchases",
  "results": [
    {
      "author": "Isabel O'Brien",
      "date_modified": "2026-12-18T16:26:06+0000",
      "date_published": "2026-12-18T12:30:01+0000",
      "description": "An abandoned Nestlé factory in upstate New York, roughly 90 miles south of the Canadian border by car, shows no outward connection to the artificial intellig...",
      "duration": null,
      "id": 108571383,
      "image_url": "https://image.cnbcfm.com/api/v1/image/108572692-1797463772130-Micron_ClayNY_Site2.jpg?v=1797463824",
      "section": "Technology",
      "subtype": null,
      "summary": "After decades in decline, New York's Rust Belt finds itself at the center of the AI buildout. But can Micron spark a revival?",
      "title": "Chocolate, beer and auto parts once fueled this corner of the Rust Belt. Now comes Micron’s $100 billion AI chip bet",
      "type": "cnbcnewsstory",
      "url": "https://www.cnbc.com/2026/12/18/microns-100-billion-ai-chip-bet-comes-for-new-yorks-rust-belt.html"
    }
  ],
  "sort": "date",
  "total_pages": 279,
  "total_results": 2786
}
```

### Response fields

| Field | Meaning |
|---|---|
| `formats[].key` | The name of the content format facet, such as Articles or Special Reports. |
| `formats[].count` | The total number of search matches available within this specific format category. |
| `next_offset` | The offset value to pass into the next page request to fetch the subsequent set of results. |
| `results[].id` | The unique numeric identifier for the content item, usable to fetch full stories or media. |
| `results[].title` | The headline of the article or media item. |
| `results[].summary` | A short summary or lead paragraph describing the content. |
| `results[].section` | The editorial section under which the story was published, such as Technology or Politics. |
| `results[].date_published` | The initial publication timestamp formatted as an ISO 8601 string with time zone offset. |
| `results[].url` | The canonical web URL pointing to the published story on CNBC. |
| `total_results` | The aggregate number of matching items found across all formats for the given query. |

### Notes

- Pass the `id` from any result into [cnbc/article](article.md) or [cnbc/video](video.md) to retrieve the complete story text or video details.
- Pagination uses `offset` and `page_size`; pass the returned `next_offset` directly into the next request to advance pages.
- Filter by specific content types using the `format` parameter, or exclude a type by prefixing its name with an exclamation mark (for example, `!Press Release`).
- Data comes from CNBC and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cnbc/search-news.json`](../../../catalog/models/cnbc/search-news.json) · Store page: https://www.sandbase.ai/model/cnbc/search-news
