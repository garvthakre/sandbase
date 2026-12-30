# Composio Tool & Integration Directory Get Doc API: pricing, parameters and code examples

`composio/get-doc` · data API · Composio Tool & Integration Directory · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/composio-tool-integration-directory.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=composio%2Fget-doc#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading a specific Composio developer guide, SDK quickstart, or reference page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=composio%2Fget-doc#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=composio%2Fget-doc#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "composio/get-doc", "path": "docs/quickstart"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('composio/get-doc', {'path': 'docs/quickstart'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("composio/get-doc", {
  "path": "docs/quickstart"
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
	result, err := c.Run(ctx, "composio/get-doc", sandbase.Params{
		"path": "docs/quickstart",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/composio/get-doc` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full docs.composio.dev URL.  |
| `path` | string |  | Docs path (for example, 'docs/quickstart').  |
| `max_chars` | number |  | Max Markdown chars (default 32000).  |

## Details

This API retrieves any Composio documentation page rendered as canonical Markdown, alongside document metadata and top-level headings. It requires either a documentation path or a full documentation URL, and accepts an optional character limit.

### Use cases

- Injecting Composio SDK quickstart guides into an LLM context window.
- Reading specific API and integration references during developer agent workflows.
- Extracting section headings to outline documentation structure before fetching full articles.
- Loading developer guides discovered through documentation search queries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/composio/get-doc" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "docs/quickstart"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Max Markdown chars (default 32000). |
| `path` | string | No | Docs path (for example, 'docs/quickstart'). |
| `url` | string | No | Full docs.composio.dev URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content": "# Quickstart (/docs/quickstart)\n> Documentation index: https://docs.composio.dev/llms.txt. Fetch it to find every page.\n\nBuild an agent that chooses Composio...",
  "headings": [
    "Quickstart (/docs/quickstart)"
  ],
  "markdown_url": "https://docs.composio.dev/docs/quickstart.md",
  "path": "/docs/quickstart",
  "title": "Quickstart (/docs/quickstart)",
  "truncated": true,
  "url": "https://docs.composio.dev/docs/quickstart"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `content` | The documentation page text rendered in Markdown format. |
| `headings` | List of top-level and section headings extracted from the document. |
| `markdown_url` | Direct URL to the raw Markdown source file on docs.composio.dev. |
| `path` | Canonical documentation path, beginning with a forward slash. |
| `title` | Title of the documentation page as defined in the document header. |
| `truncated` | Boolean flag indicating whether the content was truncated according to max_chars. |
| `url` | Full public web URL of the documentation page. |

### Notes

- Target pages can be specified using either a relative 'path' (like 'docs/quickstart') or a full docs.composio.dev 'url'.
- The 'max_chars' parameter defaults to 32000; when the document exceeds this limit, 'truncated' is set to true.
- To find relevant document paths by topic or keyword before fetching, use [composio/search-docs](search-docs.md).
- Data comes from Composio Tool & Integration Directory and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/composio/get-doc.json`](../../../catalog/models/composio/get-doc.json) · Store page: https://www.sandbase.ai/model/composio/get-doc
