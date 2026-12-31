# RunPod Document Content API: pricing, parameters and code examples

`runpod/get-doc` · data API · RunPod · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/runpod.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=runpod%2Fget-doc#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Extracting full technical guidance from a specific docs.runpod.io URL or path.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=runpod%2Fget-doc#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=runpod%2Fget-doc#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "runpod/get-doc", "path": "pods/overview"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('runpod/get-doc', {'path': 'pods/overview'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("runpod/get-doc", {
  "path": "pods/overview"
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
	result, err := c.Run(ctx, "runpod/get-doc", sandbase.Params{
		"path": "pods/overview",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/runpod/get-doc` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `path` | string | yes | Relative docs path (e.g. 'pods/overview') or full docs.runpod.io URL.  |

## Details

This API retrieves structured text, section headings, code snippets, and metadata from a RunPod documentation page. It requires a target documentation path or full URL as input.

### Use cases

- Fetch full technical setup and operational instructions for RunPod Pods to display in developer workflows.
- Extract code snippets and configuration commands directly from RunPod documentation articles.
- Feed structured documentation sections into LLM context windows or retrieval-augmented generation (RAG) pipelines.
- Inspect page headers and outline structures to build documentation navigation trees.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/runpod/get-doc" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "pods/overview"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | Yes | Relative docs path (e.g. 'pods/overview') or full docs.runpod.io URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "code_blocks": [],
  "content": "Get on-demand access to powerful computing resources. Review setup, configuration, storage, networking, and operations guidance for Runpod Pods.\n\nFrom a temp...",
  "description": "Get on-demand access to powerful computing resources. Review setup, configuration, storage, networking, and operations guidance for Runpod Pods.",
  "headings": [
    "Documentation Index"
  ],
  "path": "pods/overview",
  "title": "Overview",
  "url": "https://docs.runpod.io/pods/overview"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `content` | Full text body of the documentation page, formatted as plain text. |
| `description` | Summary or meta description explaining the topic covered on the page. |
| `headings[]` | Section header titles found within the document body. |
| `path` | Relative path identifier for the documentation page, such as 'pods/overview'. |
| `title` | Primary title of the documentation article. |
| `url` | Full canonical URL of the page on docs.runpod.io. |

### Notes

- The 'path' parameter accepts either relative paths like 'pods/overview' or full URLs beginning with 'https://docs.runpod.io/'.
- Pages without code snippets return 'code_blocks' as an empty array.
- Use [runpod/search-docs](search-docs.md) to discover relevant document paths before fetching full page content.
- Data comes from RunPod and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/runpod/get-doc.json`](../../../catalog/models/runpod/get-doc.json) · Store page: https://www.sandbase.ai/model/runpod/get-doc
