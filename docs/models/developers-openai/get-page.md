# OpenAI developer docs Get Page API: pricing, parameters and code examples

`developers-openai/get-page` · data API · OpenAI developer docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openai-developer-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=developers-openai%2Fget-page#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To read or quote an official OpenAI guide, reference or cookbook page, or just one section of it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=developers-openai%2Fget-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=developers-openai%2Fget-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "developers-openai/get-page", "path": "api/docs/guides/text"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('developers-openai/get-page', {'path': 'api/docs/guides/text'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("developers-openai/get-page", {
  "path": "api/docs/guides/text"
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
	result, err := c.Run(ctx, "developers-openai/get-page", sandbase.Params{
		"path": "api/docs/guides/text",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/developers-openai/get-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a page URL on developers.openai.com or platform.openai.com/docs (redirects to developers.openai.com/api/docs). Pattern: ^https?://.  |
| `path` | string |  | Site path with or without leading slash, .md suffix or #anchor, e.g. api/docs/guides/text, api/docs/models/gpt-6-astra, llms.txt. A platform-style docs/... path maps to api/docs/....  |
| `section` | string |  | Heading text or anchor; returns that heading and everything under it.  |
| `max_chars` | number |  | Truncate content to this many characters (default 40000).  |

## Details

This API returns the full Markdown content, metadata, and heading outline of a single OpenAI developer documentation page. It accepts either a relative site path or a full documentation URL, with optional parameters to target a specific section and limit output length. Requests for nonexistent pages or missing sections return not found errors.

### Use cases

- Injecting official OpenAI guide content into an LLM prompt or retrieval-augmented generation pipeline.
- Reading a single section of an API reference guide using a heading anchor.
- Extracting a document's heading hierarchy to construct a custom table of contents.
- Retrieving clean Markdown source text from OpenAI cookbook and guide URLs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/developers-openai/get-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "api/docs/guides/text"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Truncate content to this many characters (default 40000). |
| `path` | string | No | Site path with or without leading slash, .md suffix or #anchor, e.g. api/docs/guides/text, api/docs/models/gpt-6-astra, llms.txt. A platform-style docs/... path maps to api/docs/.... |
| `section` | string | No | Heading text or anchor; returns that heading and everything under it. |
| `url` | string | No | Alternatively a page URL on developers.openai.com or platform.openai.com/docs (redirects to developers.openai.com/api/docs). Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chars": 19149,
  "content": "# Text generation\n\nWith the OpenAI API, you can use a [large language model](https://developers.openai.com/api/docs/models) to generate text from a prompt, a...",
  "description": null,
  "markdown_url": "https://developers.openai.com/api/docs/guides/text.md",
  "observed_at_ms": 1798477896554,
  "outline": [
    {
      "anchor": "text-generation",
      "level": 1,
      "text": "Text generation"
    }
  ],
  "path": "api/docs/guides/text",
  "section": null,
  "title": "Text generation",
  "truncated": false,
  "url": "https://developers.openai.com/api/docs/guides/text"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `chars` | Total character count of the returned Markdown content. |
| `content` | Clean Markdown text of the documentation page or requested section subtree. |
| `markdown_url` | Direct URL to the raw Markdown source file on developers.openai.com. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the page content was fetched. |
| `outline[]` | Array of heading objects representing the document's structure. |
| `outline[].level` | Heading hierarchy level as an integer, where 1 corresponds to an H1 tag. |
| `outline[].text` | Plain text of the heading. |
| `outline[].anchor` | URL fragment slug used to link directly to the heading. |
| `truncated` | Boolean indicating whether the content was truncated due to the max_chars limit. |
| `url` | Canonical web URL of the documentation page. |

### Notes

- Provide either a site path (such as `api/docs/guides/text`) or a full URL from `developers.openai.com` or `platform.openai.com/docs`.
- Append `#anchor` to the path or URL, or pass the `section` parameter, to retrieve only a specific heading subtree instead of the whole page.
- Content defaults to a 40,000 character maximum and can be adjusted with the `max_chars` parameter.
- To find relevant page paths across the documentation before fetching, query [developers-openai/search-docs](search-docs.md).
- Data comes from OpenAI developer docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/developers-openai/get-page.json`](../../../catalog/models/developers-openai/get-page.json) · Store page: https://www.sandbase.ai/model/developers-openai/get-page
