# Model Context Protocol Docs Page Content API: pricing, parameters and code examples

`modelcontextprotocol/get-doc` · data API · Model Context Protocol Docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/model-context-protocol-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=modelcontextprotocol%2Fget-doc#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading the full Markdown content, title, and section headings of an MCP doc, specification, or SEP page by path or full URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=modelcontextprotocol%2Fget-doc#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=modelcontextprotocol%2Fget-doc#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "modelcontextprotocol/get-doc", "path": "/docs/getting-started/intro.md"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('modelcontextprotocol/get-doc', {'path': '/docs/getting-started/intro.md'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("modelcontextprotocol/get-doc", {
  "path": "/docs/getting-started/intro.md"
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
	result, err := c.Run(ctx, "modelcontextprotocol/get-doc", sandbase.Params{
		"path": "/docs/getting-started/intro.md",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/modelcontextprotocol/get-doc` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `path` | string | yes | Doc path (e.g. '/docs/getting-started/intro' or 'specification/2026-07-28') or full modelcontextprotocol.io URL.  |

## Details

This API retrieves the full Markdown content, page title, and section headings for a specific Model Context Protocol (MCP) documentation or specification page. It requires a single input parameter, path, which accepts either a relative document path or a full modelcontextprotocol.io URL.

### Use cases

- Ingesting full MCP specification text into a retrieval-augmented generation (RAG) system.
- Displaying rendered documentation and section navigation inside an internal developer dashboard.
- Extracting page headings to dynamically build a table of contents for offline reading.
- Auditing MCP specification text automatically for protocol compliance and version changes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/modelcontextprotocol/get-doc" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "/docs/getting-started/intro.md"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | Yes | Doc path (e.g. '/docs/getting-started/intro' or 'specification/2026-07-28') or full modelcontextprotocol.io URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "headings": [
    "What can MCP enable?"
  ],
  "markdown": "> ## Documentation Index\n> Fetch the complete documentation index at: https://modelcontextprotocol.io/llms.txt\n> Use this file to discover all available page...",
  "path": "/docs/getting-started/intro.md",
  "title": "What is the Model Context Protocol (MCP)?",
  "url": "https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro.md"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `headings[]` | A section header text found within the documentation page. |
| `markdown` | The complete page content formatted as clean Markdown text. |
| `path` | The relative path to the documentation or specification file. |
| `title` | The primary title of the document as a plain text string. |
| `url` | The canonical URL to the hosted page on modelcontextprotocol.io. |

### Notes

- The path parameter accepts relative paths with or without file extensions (such as '/docs/getting-started/intro.md') or absolute modelcontextprotocol.io URLs.
- To discover valid paths across documentation versions, query [modelcontextprotocol/list-docs](list-docs.md) or [modelcontextprotocol/list-spec-versions](list-spec-versions.md).
- Returned Markdown retains original structural syntax, including blockquotes, links, and code blocks.
- Data comes from Model Context Protocol Docs and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/modelcontextprotocol/get-doc.json`](../../../catalog/models/modelcontextprotocol/get-doc.json) · Store page: https://www.sandbase.ai/model/modelcontextprotocol/get-doc
