# LM Studio Documentation Content API: pricing, parameters and code examples

`lmstudio/get-doc` · data API · LM Studio · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lm-studio.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lmstudio%2Fget-doc#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading the full Markdown content of an LM Studio doc or `lms` CLI guide by path or lmstudio.ai/docs URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lmstudio%2Fget-doc#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lmstudio%2Fget-doc#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lmstudio/get-doc", "path": "cli/serve/server-start"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lmstudio/get-doc', {'path': 'cli/serve/server-start'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lmstudio/get-doc", {
  "path": "cli/serve/server-start"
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
	result, err := c.Run(ctx, "lmstudio/get-doc", sandbase.Params{
		"path": "cli/serve/server-start",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lmstudio/get-doc` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `path` | string | yes | Relative LM Studio docs path (e.g. 'cli', 'cli/serve/server-start', 'developer') or full https://lmstudio.ai/docs/... URL.  |

## Details

This API returns the full Markdown content and metadata for an LM Studio documentation or CLI guide page. It requires a target document identifier provided as either a relative documentation path or a complete lmstudio.ai/docs URL.

### Use cases

- Displaying CLI command documentation and flag references inside a terminal tool or developer plugin.
- Ingesting full LM Studio guide pages into a local retrieval-augmented generation (RAG) pipeline.
- Retrieving full instructions and code samples after locating a page path with search.
- Programmatically auditing command parameters and defaults for lms CLI setup scripts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lmstudio/get-doc" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "cli/serve/server-start"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | Yes | Relative LM Studio docs path (e.g. 'cli', 'cli/serve/server-start', 'developer') or full https://lmstudio.ai/docs/... URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content": "The `lms server start` command launches the LM Studio local server, allowing you to interact with loaded models via HTTP API calls.\n\nFlags [#flags]\n\n<DocsPar...",
  "headings": [
    "server start"
  ],
  "markdown_url": "https://lmstudio.ai/docs/cli/serve/server-start.md",
  "path": "cli/serve/server-start",
  "title": "server start",
  "url": "https://lmstudio.ai/docs/cli/serve/server-start"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `content` | The full text body of the documentation page formatted in Markdown. |
| `headings` | A list of section heading titles found within the document. |
| `headings[]` | A single heading string extracted from the document. |
| `markdown_url` | The direct public URL to the raw Markdown file on lmstudio.ai. |
| `path` | The normalized relative path of the documentation page. |
| `title` | The primary title of the document or command guide. |
| `url` | The canonical web URL of the rendered documentation page on lmstudio.ai. |

### Notes

- The path parameter accepts either relative paths such as cli/serve/server-start or full URLs starting with https://lmstudio.ai/docs/.
- You can find valid paths across all documentation topics using [lmstudio/search-docs](search-docs.md).
- To enumerate available command-line reference pages, query [lmstudio/list-cli-guides](list-cli-guides.md).
- Data comes from LM Studio and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lmstudio/get-doc.json`](../../../catalog/models/lmstudio/get-doc.json) · Store page: https://www.sandbase.ai/model/lmstudio/get-doc
