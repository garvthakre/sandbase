# Claude Developer Platform Docs Guide Content API: pricing, parameters and code examples

`platform-claude/get-page` · data API · Claude Developer Platform docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/claude-developer-platform-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=platform-claude%2Fget-page#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To read official guidance such as vision or PDF input limits, thinking and effort, or a model's migration guide, ideally one section at a time.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=platform-claude%2Fget-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=platform-claude%2Fget-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "platform-claude/get-page", "path": "build-with-claude/vision"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('platform-claude/get-page', {'path': 'build-with-claude/vision'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("platform-claude/get-page", {
  "path": "build-with-claude/vision"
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
	result, err := c.Run(ctx, "platform-claude/get-page", sandbase.Params{
		"path": "build-with-claude/vision",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/platform-claude/get-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a docs URL, e.g. https://platform.claude.com/docs/en/build-with-claude/pdf-support#check-pdf-requirements. Pattern: ^https?://.  |
| `path` | string |  | Docs path such as `build-with-claude/vision` (a `/docs/en/` prefix, `.md` suffix or `#anchor` is accepted).  |
| `section` | string |  | Heading text or anchor to return only that section, e.g. `Image limits and costs`.  |
| `max_chars` | number |  | Truncate `content` to this many characters; the whole text is returned when omitted.  |

## Details

Retrieves the Markdown content, heading outline, and metadata for an official Claude Developer Platform documentation page. It accepts either a relative documentation path or a full URL from platform.claude.com, docs.claude.com, or docs.anthropic.com. You can optionally request a specific section heading or cap the returned character count.

### Use cases

- Extracting official API limits and requirements for features such as vision and PDF inputs.
- Fetching specific sections of model migration guides without retrieving the entire document.
- Inspecting the heading hierarchy of a topic to navigate relevant subheadings.
- Ingesting developer platform documentation directly into LLM prompts as clean Markdown.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/platform-claude/get-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "build-with-claude/vision"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Truncate `content` to this many characters; the whole text is returned when omitted. |
| `path` | string | No | Docs path such as `build-with-claude/vision` (a `/docs/en/` prefix, `.md` suffix or `#anchor` is accepted). |
| `section` | string | No | Heading text or anchor to return only that section, e.g. `Image limits and costs`. |
| `url` | string | No | Alternatively a docs URL, e.g. https://platform.claude.com/docs/en/build-with-claude/pdf-support#check-pdf-requirements. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chars": 55281,
  "content": "This guide describes how to send images to Claude, the limits and costs that apply, and where to find guidance for [coordinate-based workflows](https://platf...",
  "description": "Send images to Claude through the API and learn which limits and costs apply.",
  "markdown_url": "https://platform.claude.com/docs/en/build-with-claude/vision.md",
  "observed_at_ms": 1798477981049,
  "outline": [
    {
      "anchor": "send-images-to-claude",
      "level": 2,
      "text": "Send images to Claude"
    }
  ],
  "path": "build-with-claude/vision",
  "section": null,
  "title": "Vision",
  "truncated": false,
  "url": "https://platform.claude.com/docs/en/build-with-claude/vision"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The title of the documentation page. |
| `description` | A summary of the documentation page. |
| `content` | The raw Markdown content of the full page or requested section. |
| `chars` | The total character count of the returned Markdown content. |
| `truncated` | Boolean flag indicating whether the content was truncated to fit the max_chars limit. |
| `markdown_url` | The direct URL to the source Markdown file. |
| `observed_at_ms` | Unix timestamp in milliseconds when the documentation page was retrieved. |
| `outline[]` | Array of heading items that define the page structure. |
| `outline[].level` | The numeric heading depth, such as 2 for H2 or 3 for H3. |
| `outline[].anchor` | The URL fragment identifier slug for the heading. |

### Notes

- You can isolate a specific section subtree by passing its heading text or anchor in the `section` parameter, or by appending an `#anchor` directly to the `path` or `url`.
- Pages that have permanently moved to separate domains return a `not_found` error containing the replacement URL.
- To find documentation paths and URLs across the developer platform before fetching, use [platform-claude/search-docs](search-docs.md).
- Data comes from Claude Developer Platform docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/platform-claude/get-page.json`](../../../catalog/models/platform-claude/get-page.json) · Store page: https://www.sandbase.ai/model/platform-claude/get-page
