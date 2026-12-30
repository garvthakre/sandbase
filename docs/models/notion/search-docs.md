# Notion Docs, Help Center, Search Docs API: pricing, parameters and code examples

`notion/search-docs` · data API · Notion Docs, Help Center, · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/notion-docs-help-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=notion%2Fsearch-docs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find which Notion API or developer docs page and section covers a topic (data sources, filters, webhooks, OAuth, rate limits, MCP tools).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=notion%2Fsearch-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=notion%2Fsearch-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "notion/search-docs", "query": "query a data source with filters"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('notion/search-docs', {'query': 'query a data source with filters'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("notion/search-docs", {
  "query": "query a data source with filters"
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
	result, err := c.Run(ctx, "notion/search-docs", sandbase.Params{
		"query": "query a data source with filters",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/notion/search-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum hits, 1-10 (the server returns at most 10). Defaults to 10.  |
| `query` | string | yes | Search text, e.g. `query a data source with filters`.  |
| `max_snippet_chars` | number |  | Cut each snippet to this many characters. Defaults to 1500.  |

## Details

This API performs a semantic search across Notion developer documentation, guides, and references. It takes a text query and returns ranked document matches containing page paths, section anchors, direct URLs, and Markdown snippets.

### Use cases

- Find specific API reference endpoints and query structures for database filtering or webhooks.
- Look up command syntax and parameters within the Notion CLI and SDK guides.
- Identify the page path and section anchor needed to fetch full text using the get-page API.
- Discover integration guides and configuration options for custom blocks and MCP tools.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/notion/search-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "query a data source with filters"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum hits, 1-10 (the server returns at most 10). Defaults to 10. |
| `max_snippet_chars` | number | No | Cut each snippet to this many characters. Defaults to 1500. |
| `query` | string | Yes | Search text, e.g. `query a data source with filters`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "observed_at_ms": 1798475126486,
  "query": "query a data source with filters",
  "results": [
    {
      "anchor": "filtering",
      "markdown_url": "https://developers.notion.com/reference/query-a-data-source.md",
      "path": "reference/query-a-data-source",
      "rank": 1,
      "snippet": "### Filtering\n\nUse [filters](/reference/filter-data-source-entries) to match property values. Combine conditions with `and` or `or`. This filter returns rows...",
      "snippet_chars": 2213,
      "snippet_truncated": true,
      "title": "Filtering",
      "url": "https://developers.notion.com/reference/query-a-data-source#filtering"
    }
  ],
  "source_url": "https://developers.notion.com/mcp"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of search results included in the response. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the search query was executed. |
| `results[].rank` | The 1-based relevance ranking of the result. |
| `results[].title` | The title or heading of the matched documentation section. |
| `results[].path` | The relative documentation path for the page, usable as an identifier for full page retrieval. |
| `results[].anchor` | The HTML anchor identifier for the specific section on the page. |
| `results[].snippet` | A Markdown text excerpt from the matched section. |
| `results[].snippet_truncated` | Whether the returned snippet was truncated to stay within character limits. |
| `results[].url` | The full web URL pointing directly to the anchored section on developers.notion.com. |

### Notes

- The `limit` parameter accepts values between 1 and 10; requests cannot exceed 10 results.
- Snippets default to a maximum length of 1,500 characters unless modified via `max_snippet_chars`.
- Because the search operates semantically, obscure or loosely matched queries will still return the closest related hits instead of an empty list.
- Pass a result's `path` and `anchor` to [notion/get-page](get-page.md) as `path` and `section` to fetch complete document content.
- Data comes from Notion Docs, Help Center, and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/notion/search-docs.json`](../../../catalog/models/notion/search-docs.json) · Store page: https://www.sandbase.ai/model/notion/search-docs
