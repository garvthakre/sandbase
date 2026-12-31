# ComfyUI Registry & Documentation Guides & Tutorials API: pricing, parameters and code examples

`comfy/get-doc` · data API · ComfyUI Registry & Documentation · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/comfyui-registry-documentation.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=comfy%2Fget-doc#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading ComfyUI tutorials, custom node developer guides, built-in node references, or Comfy Cloud documentation.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=comfy%2Fget-doc#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=comfy%2Fget-doc#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "comfy/get-doc", "path": "get_started/cloud"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('comfy/get-doc', {'path': 'get_started/cloud'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("comfy/get-doc", {
  "path": "get_started/cloud"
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
	result, err := c.Run(ctx, "comfy/get-doc", sandbase.Params{
		"path": "get_started/cloud",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/comfy/get-doc` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full docs.comfy.org URL.  |
| `path` | string |  | Documentation path relative to docs.comfy.org (for example, 'get_started/cloud').  |

## Details

This API retrieves content from an official ComfyUI documentation page and returns it formatted as Markdown alongside page metadata. It accepts either a relative documentation path or a full URL targeting docs.comfy.org.

### Use cases

- Load official Comfy Cloud setup guides and comparison charts into an LLM context window.
- Fetch step-by-step developer tutorials for building custom ComfyUI nodes.
- Display built-in node references within an external IDE or workflow builder.
- Programmatically index and extract topic headings across the ComfyUI documentation site.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/comfy/get-doc" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "get_started/cloud"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | No | Documentation path relative to docs.comfy.org (for example, 'get_started/cloud'). |
| `url` | string | No | Full docs.comfy.org URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "description": "Comfy Cloud runs ComfyUI on managed NVIDIA GPUs in your browser, with models and nodes preinstalled. Compare it with a local install and start from a template.",
  "headings": [
    "What is Comfy Cloud?"
  ],
  "markdown": "> ## Documentation Index\n> Fetch the complete documentation index at: https://docs.comfy.org/llms.txt\n> Use this file to discover all available pages before ...",
  "path": "get_started/cloud",
  "title": "Comfy Cloud: run ComfyUI in your browser",
  "url": "https://docs.comfy.org/get_started/cloud"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The main title of the documentation page as a string. |
| `description` | A short summary of the page content. |
| `headings[]` | A section title found within the document. |
| `markdown` | The full body of the documentation page formatted as raw Markdown text. |
| `path` | The relative URL path of the page on docs.comfy.org. |
| `url` | The complete HTTPS URL of the fetched documentation page. |

### Notes

- You can specify the target page using either the relative 'path' parameter (such as 'get_started/cloud') or the complete 'url' parameter.
- The 'markdown' field often includes a header pointing to the global documentation index file at 'https://docs.comfy.org/llms.txt'.
- If you need technical specifications or schemas for specific custom nodes instead of narrative documentation, use [comfy/get-node](get-node.md).
- Data comes from ComfyUI Registry & Documentation and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/comfy/get-doc.json`](../../../catalog/models/comfy/get-doc.json) · Store page: https://www.sandbase.ai/model/comfy/get-doc
