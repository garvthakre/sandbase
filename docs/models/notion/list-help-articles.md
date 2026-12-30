# Notion Docs, Help Center, List Help Articles API: pricing, parameters and code examples

`notion/list-help-articles` · data API · Notion Docs, Help Center, · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/notion-docs-help-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=notion%2Flist-help-articles#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To search the help center by topic (for example `q: database`), to find a slug before help_article, or to see which help pages changed since a date (the sitemap lastmod).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=notion%2Flist-help-articles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=notion%2Flist-help-articles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "notion/list-help-articles"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('notion/list-help-articles', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("notion/list-help-articles", {});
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
	result, err := c.Run(ctx, "notion/list-help-articles", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/notion/list-help-articles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Words that must all appear in the slug, e.g. `database views`.  |
| `kind` | string |  | Only articles or only guides.  |
| `limit` | number |  | Page size, 1-500. Defaults to 50.  |
| `since` | string |  | Only pages modified on or after this day. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `locale` | string |  | Help center locale: `en` (default) or one of `ar`, `da`, `de`, `en-gb`, `es`, `es-es`, `fi`, `fr`, `he`, `id`, `it`, `ja`, `ko`, `nb`, `nl`, `pt`, `sv`, `th`, `vi`, `zh-cn`, `zh-tw`. Aliases such as `zh`, `pt-br` and…  |
| `offset` | number |  | Records to skip. Defaults to 0.  |

## Details

This API returns an index of Notion help center articles and guides sorted by most recently updated, providing each entry's slug, type, URL, and last-modified timestamp. It accepts optional filters for text queries against the slug, content kind, modification date, and locale. It also supports offset-based pagination.

### Use cases

- Look up article slugs by keyword to retrieve full content via the help article endpoint.
- Track help documentation updates by filtering for pages modified after a specific date.
- Enumerate all published articles and guides across various language locales.
- Separate general help articles from step-by-step guides using the kind filter.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/notion/list-help-articles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `kind` | string | No | Only articles or only guides. |
| `limit` | number | No | Page size, 1-500. Defaults to 50. |
| `locale` | string | No | Help center locale: `en` (default) or one of `ar`, `da`, `de`, `en-gb`, `es`, `es-es`, `fi`, `fr`, `he`, `id`, `it`, `ja`, `ko`, `nb`, `nl`, `pt`, `sv`, `th`, `vi`, `zh-cn`, `zh-tw`. Aliases such as `zh`, `pt-br` and `en-au` map to their site locale. A localized URL selects its locale too. |
| `offset` | number | No | Records to skip. Defaults to 0. |
| `q` | string | No | Words that must all appear in the slug, e.g. `database views`. |
| `since` | string | No | Only pages modified on or after this day. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "articles": [
    {
      "kind": "article",
      "last_modified": "2026-12-25T10:12:42.338Z",
      "slug": "mcp-connections-for-custom-agents",
      "url": "https://www.notion.com/help/mcp-connections-for-custom-agents"
    }
  ],
  "count": 50,
  "next_offset": 50,
  "observed_at_ms": 1798475118790,
  "query": {
    "kind": null,
    "limit": 50,
    "locale": "en",
    "offset": 0,
    "q": null,
    "since": null
  },
  "source_url": "https://www.notion.com/help/sitemap.xml",
  "total_count": 494
}
```

### Response fields

| Field | Meaning |
|---|---|
| `articles[]` | List of help center entries matching the query parameters. |
| `articles[].kind` | Classification of the document, typically article or guide. |
| `articles[].last_modified` | ISO 8601 UTC timestamp of when the page was last updated. |
| `articles[].slug` | URL path identifier for the article or guide. |
| `articles[].url` | Full web URL to the help page. |
| `count` | Number of articles returned in the current response. |
| `next_offset` | Offset value to pass in the next request for the subsequent page of results. |
| `observed_at_ms` | Unix timestamp in milliseconds when the index was collected. |
| `total_count` | Total number of articles and guides matching the query across all pages. |

### Notes

- The `q` parameter matches against URL slugs rather than full page text, and every word in the query must be present in the slug.
- The `since` filter requires dates formatted as YYYY-MM-DD.
- Pagination is configured using `limit` (between 1 and 500, default 50) and `offset`.
- This index does not include page titles or body text; use [notion/help-article](help-article.md) with a returned slug to retrieve full page content, or [notion/help-category](help-category.md) to see titles by category.
- Data comes from Notion Docs, Help Center, and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/notion/list-help-articles.json`](../../../catalog/models/notion/list-help-articles.json) · Store page: https://www.sandbase.ai/model/notion/list-help-articles
