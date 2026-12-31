# Claude Code Docs Page Index API: pricing, parameters and code examples

`claude-code-docs/list-pages` · data API · Claude Code Docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/claude-code-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=claude-code-docs%2Flist-pages#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To discover every Claude Code docs page, or the pages of one area such as Agent SDK, Plugins or Configuration, before reading them with get_page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=claude-code-docs%2Flist-pages#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=claude-code-docs%2Flist-pages#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "claude-code-docs/list-pages"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('claude-code-docs/list-pages', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("claude-code-docs/list-pages", {});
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
	result, err := c.Run(ctx, "claude-code-docs/list-pages", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/claude-code-docs/list-pages` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Case-insensitive substring matched against title, path and description.  |
| `group` | string |  | Case-insensitive substring matched against navigation group names, e.g. `Agent SDK`.  |
| `limit` | number |  | Defaults to 100.  |
| `offset` | number |  | Defaults to 0.  |
| `language` | string |  | Docs language as it appears in page paths. Defaults to `en`.  |

## Details

This API returns an index of Claude Code documentation pages, including page titles, URLs, Markdown source URLs, descriptions, and navigation hierarchy. All query parameters are optional, allowing requests to filter by keyword and navigation group or paginate using limit and offset.

### Use cases

- List all documentation pages within a specific navigation group like Agent SDK or Plugins.
- Discover page URLs and Markdown URLs before fetching full content using get-page.
- Search for documentation topics matching a keyword across titles, paths, and descriptions.
- Build a local table of contents or sitemap of the Claude Code documentation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/claude-code-docs/list-pages" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `group` | string | No | Case-insensitive substring matched against navigation group names, e.g. `Agent SDK`. |
| `language` | string | No | Docs language as it appears in page paths. Defaults to `en`. |
| `limit` | number | No | Defaults to 100. |
| `offset` | number | No | Defaults to 0. |
| `q` | string | No | Case-insensitive substring matched against title, path and description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "language": "en",
  "next_offset": 100,
  "observed_at_ms": 1797167772461,
  "pages": [
    {
      "description": "Claude Code is an agentic coding tool that reads your codebase, edits files, runs commands, and integrates with your development tools. Available in your ter...",
      "group": "Getting started > Overview > Getting started",
      "group_path": [
        "Getting started"
      ],
      "markdown_url": "https://code.claude.com/docs/en/overview.md",
      "slug": "overview",
      "title": "Overview",
      "url": "https://code.claude.com/docs/en/overview"
    }
  ],
  "query": {
    "group": null,
    "limit": 100,
    "offset": 0,
    "q": null
  },
  "source_url": "https://code.claude.com/docs/llms.txt",
  "total_count": 228
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of page records returned in the current response. |
| `next_offset` | The offset value to use in the next request to fetch the following page of results, or null if there are no more pages. |
| `total_count` | The total number of documentation pages matching the query criteria. |
| `pages[].title` | The human-readable title of the documentation page. |
| `pages[].slug` | The URL slug identifier for the documentation page. |
| `pages[].url` | The canonical web URL of the documentation page. |
| `pages[].markdown_url` | The direct URL to the raw Markdown version of the page. |
| `pages[].group` | The full breadcrumb navigation hierarchy for the page formatted as a string delimited by ' > '. |
| `pages[].group_path` | An array of strings representing each level in the page's navigation path. |
| `pages[].description` | A short summary or excerpt describing the contents of the page. |

### Notes

- Results default to 100 items per request and can be paginated by passing the next_offset value into the offset parameter.
- The q parameter performs a case-insensitive substring search across the page title, slug path, and description.
- Use the page slugs or URLs discovered here with [claude-code-docs/get-page](get-page.md) to retrieve the complete page content.
- Data comes from Claude Code Docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/claude-code-docs/list-pages.json`](../../../catalog/models/claude-code-docs/list-pages.json) · Store page: https://www.sandbase.ai/model/claude-code-docs/list-pages
