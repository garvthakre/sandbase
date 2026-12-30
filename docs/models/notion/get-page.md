# Notion Docs, Help Center, Get Page API: pricing, parameters and code examples

`notion/get-page` · data API · Notion Docs, Help Center, · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/notion-docs-help-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=notion%2Fget-page#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To read Notion API reference pages (endpoints, objects, errors, limits), developer guides, Notion MCP, CLI and Workers docs, or the API changelog page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=notion%2Fget-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=notion%2Fget-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "notion/get-page", "path": "guides/notion-api/quick-start"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('notion/get-page', {'path': 'guides/notion-api/quick-start'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("notion/get-page", {
  "path": "guides/notion-api/quick-start"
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
	result, err := c.Run(ctx, "notion/get-page", sandbase.Params{
		"path": "guides/notion-api/quick-start",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/notion/get-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A developers.notion.com page URL, as an alternative to `path`.  |
| `path` | string |  | Page path, e.g. `reference/request-limits` or `guides/get-started/overview`. `.md` and `#anchor` are accepted.  |
| `section` | string |  | Heading text or anchor (case-insensitive); returns only that heading and its subsections. A URL anchor selects it too.  |
| `max_chars` | number |  | Cut `content` to this many characters; `chars` still reports the full length.  |

## Details

This API retrieves Notion developer documentation pages formatted as clean Markdown, including page titles, descriptions, and structured heading outlines. It accepts a target documentation page path or full `developers.notion.com` URL, with optional section filtering and character limits.

### Use cases

- Fetch API endpoint references or schema guides to inspect parameter specifications and payload structures.
- Retrieve the document outline first using a character limit to locate relevant subsections before reading full text.
- Extract specific guides for building Notion MCP servers, CLI tooling, or Cloudflare Workers integrations.
- Pull error code references and rate-limiting rules directly into automated developer workflows.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/notion/get-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "guides/notion-api/quick-start"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Cut `content` to this many characters; `chars` still reports the full length. |
| `path` | string | No | Page path, e.g. `reference/request-limits` or `guides/get-started/overview`. `.md` and `#anchor` are accepted. |
| `section` | string | No | Heading text or anchor (case-insensitive); returns only that heading and its subsections. A URL anchor selects it too. |
| `url` | string | No | A developers.notion.com page URL, as an alternative to `path`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chars": 8380,
  "content": "# Quickstart\n\n> Create a page in your Notion workspace with a personal access token and a single API request.\n\nBuild tools and automations that create pages,...",
  "description": "Create a page in your Notion workspace with a personal access token and a single API request.",
  "markdown_url": "https://developers.notion.com/guides/notion-api/quick-start.md",
  "observed_at_ms": 1798477947144,
  "outline": [
    {
      "anchor": "step-1-get-a-personal-access-token",
      "level": 2,
      "text": "Step 1: Get a personal access token"
    }
  ],
  "path": "guides/notion-api/quick-start",
  "section": null,
  "title": "Quickstart",
  "truncated": false,
  "url": "https://developers.notion.com/guides/notion-api/quick-start"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The title of the requested Notion documentation page. |
| `description` | A brief summary of the page's topic or instructions. |
| `content` | The documentation body formatted as Markdown text. |
| `chars` | The total character count of the full page or section content before any truncation. |
| `truncated` | A boolean indicating whether the returned content was cut short by the max_chars parameter. |
| `outline[].text` | The plain text title of a section heading within the page. |
| `outline[].level` | The heading level in the Markdown hierarchy, such as 2 for an H2. |
| `outline[].anchor` | The URL fragment identifier slug corresponding to the heading. |
| `observed_at_ms` | The timestamp indicating when the document was fetched, measured in Unix epoch milliseconds. |
| `markdown_url` | The direct URL to the raw Markdown version of the documentation page. |

### Notes

- You can target specific sections by providing a heading name or anchor slug in the `section` parameter, or by appending an anchor fragment to the input `url` or `path`.
- If a requested page path or section does not exist, the API returns a `not_found` error.
- Setting `max_chars` limits the length of `content` and sets `truncated` to true, while `chars` still reflects the full character length.
- To search for unknown page paths across the developer documentation, use [notion/search-docs](search-docs.md).
- Data comes from Notion Docs, Help Center, and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/notion/get-page.json`](../../../catalog/models/notion/get-page.json) · Store page: https://www.sandbase.ai/model/notion/get-page
