# Notion Docs, Help Center, List Pages API: pricing, parameters and code examples

`notion/list-pages` · data API · Notion Docs, Help Center, · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/notion-docs-help-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=notion%2Flist-pages#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To discover every Notion developer docs page, or the pages of one area such as the API reference, webhooks, Notion MCP, CLI or Workers, before reading them with get_page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=notion%2Flist-pages#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=notion%2Flist-pages#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "notion/list-pages"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('notion/list-pages', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("notion/list-pages", {});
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
	result, err := c.Run(ctx, "notion/list-pages", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/notion/list-pages` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Case-insensitive text matched against title, path and description.  |
| `group` | string |  | Directory prefix of the page path, e.g. `reference`, `reference/webhooks`, `guides/mcp`, `cli`.  |
| `limit` | number |  | Page size, 1-500. Defaults to 100.  |
| `offset` | number |  | Records to skip. Defaults to 0.  |

## Details

This API lists pages from the Notion developer documentation index. It returns metadata for each document including its title, path, group, summary description, and web and Markdown URLs. Requests accept optional keyword and directory filters alongside pagination parameters.

### Use cases

- Locating documentation paths before fetching full content via [notion/get-page](get-page.md).
- Filtering documentation specifically to the API reference, webhooks, or guide sections.
- Searching developer guides for specific features like personal access tokens or OAuth.
- Mapping and syncing the complete index of Notion developer documentation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/notion/list-pages" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `group` | string | No | Directory prefix of the page path, e.g. `reference`, `reference/webhooks`, `guides/mcp`, `cli`. |
| `limit` | number | No | Page size, 1-500. Defaults to 100. |
| `offset` | number | No | Records to skip. Defaults to 0. |
| `q` | string | No | Case-insensitive text matched against title, path and description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "next_offset": 100,
  "observed_at_ms": 1798475120749,
  "pages": [
    {
      "description": "Create a page in your Notion workspace with a personal access token and a single API request.",
      "group": "guides/notion-api",
      "markdown_url": "https://developers.notion.com/guides/notion-api/quick-start.md",
      "path": "guides/notion-api/quick-start",
      "title": "Quickstart",
      "url": "https://developers.notion.com/guides/notion-api/quick-start"
    }
  ],
  "query": {
    "group": null,
    "limit": 100,
    "offset": 0,
    "q": null
  },
  "source_url": "https://developers.notion.com/llms.txt",
  "total_count": 324
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of documentation page records returned in the current page. |
| `next_offset` | The offset value to provide in the next request to fetch the subsequent page of results. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the documentation index was read. |
| `pages[].title` | The human-readable title of the documentation page. |
| `pages[].description` | A brief summary of the topic or instructions covered on the page. |
| `pages[].group` | The directory grouping prefix corresponding to the section of documentation, such as guides/notion-api. |
| `pages[].path` | The unique relative path of the page within the developer docs. |
| `pages[].markdown_url` | The direct URL to the raw Markdown version of the page. |
| `pages[].url` | The standard web URL to view the documentation page in a browser. |
| `total_count` | The total number of documentation pages matching the query across all pages. |

### Notes

- Pagination is handled using `limit` (between 1 and 500, defaulting to 100) and `offset` (defaulting to 0).
- Filter by directory hierarchy using `group` (e.g., `reference`, `cli`, or `guides/mcp`) or search titles, paths, and descriptions with the case-insensitive `q` parameter.
- Use the returned `path` values as inputs to [notion/get-page](get-page.md) to retrieve full document contents.
- Data comes from Notion Docs, Help Center, and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/notion/list-pages.json`](../../../catalog/models/notion/list-pages.json) · Store page: https://www.sandbase.ai/model/notion/list-pages
