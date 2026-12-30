# Notion Docs, Help Center, Help Article API: pricing, parameters and code examples

`notion/help-article` · data API · Notion Docs, Help Center, · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/notion-docs-help-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=notion%2Fhelp-article#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To read how a Notion product feature works (databases, views, formulas, sharing, permissions, Notion AI, MCP, billing and plans) from Notion's official help center, in English or a localized edition.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=notion%2Fhelp-article#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=notion%2Fhelp-article#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "notion/help-article", "slug": "mcp-connections-for-custom-agents"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('notion/help-article', {'slug': 'mcp-connections-for-custom-agents'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("notion/help-article", {
  "slug": "mcp-connections-for-custom-agents"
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
	result, err := c.Run(ctx, "notion/help-article", sandbase.Params{
		"slug": "mcp-connections-for-custom-agents",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/notion/help-article` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A www.notion.com help URL in any locale (e.g. https://www.notion.com/ja/help/make-a-database), as an alternative to `slug`.  |
| `slug` | string |  | Article slug such as `make-a-database`, or `guides/<slug>` for a guide.  |
| `locale` | string |  | Help center locale: `en` (default) or one of `ar`, `da`, `de`, `en-gb`, `es`, `es-es`, `fi`, `fr`, `he`, `id`, `it`, `ja`, `ko`, `nb`, `nl`, `pt`, `sv`, `th`, `vi`, `zh-cn`, `zh-tw`. Aliases such as `zh`, `pt-br` and…  |
| `section` | string |  | Heading text or anchor (case-insensitive); returns only that heading and its subsections. A URL anchor selects it too.  |
| `max_chars` | number |  | Cut `content` to this many characters; `chars` still reports the full length.  |

## Details

This API retrieves a Notion help center article or guide converted into Markdown from its rendered page. It requires either an article slug or a full Notion help center URL, with optional parameters to select a locale or extract a specific section heading. It returns the article text, outline anchors, category metadata, and sitemap modification timestamps.

### Use cases

- Load official Notion feature documentation directly into an internal knowledge base or AI agent.
- Track product documentation updates over time by polling the article's last-modified timestamp.
- Display localized Notion help guides across any of the 22 supported language editions.
- Fetch specific subsections of long help documents by providing a section anchor or heading name.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/notion/help-article" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "mcp-connections-for-custom-agents"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | No | Help center locale: `en` (default) or one of `ar`, `da`, `de`, `en-gb`, `es`, `es-es`, `fi`, `fr`, `he`, `id`, `it`, `ja`, `ko`, `nb`, `nl`, `pt`, `sv`, `th`, `vi`, `zh-cn`, `zh-tw`. Aliases such as `zh`, `pt-br` and `en-au` map to their site locale. A localized URL selects its locale too. |
| `max_chars` | number | No | Cut `content` to this many characters; `chars` still reports the full length. |
| `section` | string | No | Heading text or anchor (case-insensitive); returns only that heading and its subsections. A URL anchor selects it too. |
| `slug` | string | No | Article slug such as `make-a-database`, or `guides/<slug>` for a guide. |
| `url` | string | No | A www.notion.com help URL in any locale (e.g. https://www.notion.com/ja/help/make-a-database), as an alternative to `slug`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": {
    "name": "Custom Agents",
    "slug": "custom-agents",
    "url": "https://www.notion.com/help/category/custom-agents"
  },
  "chars": 10292,
  "content": "MCP (Model Context Protocol) connections let your Custom Agent securely connect to external apps. With MCP connections, your agent can read information and t...",
  "description": "Connect your Custom Agents to external systems and data sources with MCP.",
  "kind": "article",
  "locale": "en",
  "observed_at_ms": 1798477950869,
  "outline": [
    {
      "anchor": "what-are-mcp-connections",
      "level": 2,
      "text": "What are MCP connections?"
    }
  ],
  "section": null,
  "slug": "mcp-connections-for-custom-agents",
  "title": "MCP connections for Custom Agents",
  "truncated": false,
  "updated_at": "2026-12-25T10:12:42.338Z",
  "url": "https://www.notion.com/help/mcp-connections-for-custom-agents"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The main headline of the help center article or guide. |
| `slug` | The URL slug identifier for the article, or guides/<slug> for a guide. |
| `locale` | The language and regional locale code of the returned article, such as en or ja. |
| `content` | The article body converted to Markdown, where callout boxes appear as blockquotes and media is omitted. |
| `chars` | The full character count of the unclipped article content. |
| `truncated` | A boolean indicating whether content was cut short by the max_chars request parameter. |
| `outline[].anchor` | The slugified URL fragment identifier for an article heading. |
| `category.name` | The display name of the primary help category the article belongs to. |
| `updated_at` | The ISO 8601 timestamp of the article's last modification according to the locale's sitemap. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the article data was retrieved. |

### Notes

- Provide either `slug` (with an optional `locale`) or a full `url`; slugs can be discovered using [notion/list-help-articles](list-help-articles.md).
- Setting `section` limits `content` and the outline to that specific heading and its child subsections.
- Articles that redirect outside www.notion.com return `not_found`, but their parent categories can be viewed using [notion/help-category](help-category.md).
- Screenshots and embedded video assets are excluded from the Markdown output.
- Data comes from Notion Docs, Help Center, and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/notion/help-article.json`](../../../catalog/models/notion/help-article.json) · Store page: https://www.sandbase.ai/model/notion/help-article
