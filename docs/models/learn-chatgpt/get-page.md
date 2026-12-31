# ChatGPT and Codex Docs Page Content API: pricing, parameters and code examples

`learn-chatgpt/get-page` · data API · ChatGPT and Codex docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/chatgpt-and-codex-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=learn-chatgpt%2Fget-page#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get documentation pages as formatted Markdown with metadata and heading outlines by page slug or URL, with optional section filtering.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=learn-chatgpt%2Fget-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=learn-chatgpt%2Fget-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "learn-chatgpt/get-page", "slug": "hooks"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('learn-chatgpt/get-page', {'slug': 'hooks'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("learn-chatgpt/get-page", {
  "slug": "hooks"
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
	result, err := c.Run(ctx, "learn-chatgpt/get-page", sandbase.Params{
		"slug": "hooks",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/learn-chatgpt/get-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a page URL: https://learn.chatgpt.com/docs/hooks, its .md twin, or a legacy https://developers.openai.com/codex/... URL (resolved through the site redirect). A #anchor selects that section. Pattern:…  |
| `slug` | string |  | Docs slug after /docs/, e.g. hooks, agent-configuration/subagents, whats-new/devday-2026 (a trailing .md is accepted). list_pages and search_docs return slugs. Pattern:…  |
| `section` | string |  | Return only this heading and its subsections: heading text or anchor, case-insensitive (e.g. Matcher patterns or matcher-patterns). Overrides a URL anchor. Unknown sections are not_found.  |
| `max_chars` | number |  | Truncate content to this many characters.  |

## Details

This API retrieves a documentation page from learn.chatgpt.com as formatted Markdown, along with its metadata and structured heading outline. Requests identify the page using either a path slug or a full documentation URL, with optional parameters to extract a specific heading subtree or truncate the text content.

### Use cases

- Load official Codex hook lifecycle specifications into an automated workflow.
- Fetch a specific section of documentation using heading text or anchor IDs.
- Extract the heading outline of a document to generate custom navigation trees.
- Retrieve official guidance alongside canonical source URLs for inline citations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/learn-chatgpt/get-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "hooks"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Truncate content to this many characters. |
| `section` | string | No | Return only this heading and its subsections: heading text or anchor, case-insensitive (e.g. Matcher patterns or matcher-patterns). Overrides a URL anchor. Unknown sections are not_found. |
| `slug` | string | No | Docs slug after /docs/, e.g. hooks, agent-configuration/subagents, whats-new/devday-2026 (a trailing .md is accepted). list_pages and search_docs return slugs. Pattern: ^/?[A-Za-z0-9][A-Za-z0-9._-]*(/[A-Za-z0-9][A-Za-z0-9._-]*)*/?$. |
| `url` | string | No | Alternatively a page URL: https://learn.chatgpt.com/docs/hooks, its .md twin, or a legacy https://developers.openai.com/codex/... URL (resolved through the site redirect). A #anchor selects that section. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chars": 49314,
  "content": "# Hooks\n\nHooks are an extensibility framework for Codex. They let you run scripts or MCP\ntools during the agentic loop, enabling features such as:\n\n- Send th...",
  "description": "Run scripts or MCP tools during the Codex lifecycle",
  "markdown_url": "https://learn.chatgpt.com/docs/hooks.md",
  "observed_at_ms": 1798477911808,
  "outline": [
    {
      "anchor": null,
      "level": 1,
      "text": "Hooks"
    }
  ],
  "section": null,
  "slug": "hooks",
  "title": "Hooks",
  "truncated": false,
  "url": "https://learn.chatgpt.com/docs/hooks"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The title of the documentation page as extracted from the document. |
| `description` | A brief summary of the page topic sourced from llms.txt. |
| `slug` | The path identifier of the document located after /docs/. |
| `url` | The canonical web URL of the rendered documentation page. |
| `markdown_url` | The direct URL pointing to the raw Markdown source file. |
| `chars` | The total character count of the returned Markdown content. |
| `content` | The page body formatted as Markdown text with boilerplate navigation removed. |
| `outline[].level` | The integer heading level, where 1 corresponds to h1. |
| `outline[].text` | The plain text displayed within the heading. |
| `outline[].anchor` | The URL fragment identifier for the heading, or null if unassigned. |

### Notes

- Identify pages by passing either `slug` (discoverable via [learn-chatgpt/list-pages](list-pages.md) and [learn-chatgpt/search-docs](search-docs.md)) or a full `url`.
- Filter to a subsection by providing a case-insensitive heading title or anchor in `section`, or by appending a `#anchor` to the `url` parameter.
- Requests for non-existent slugs or invalid section names return a `not_found` error status.
- Data comes from ChatGPT and Codex docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/learn-chatgpt/get-page.json`](../../../catalog/models/learn-chatgpt/get-page.json) · Store page: https://www.sandbase.ai/model/learn-chatgpt/get-page
