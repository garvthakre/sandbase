# Modal Documentation Page API: pricing, parameters and code examples

`modal/get-doc` · data API · Modal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/modal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=modal%2Fget-doc#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading a specific Modal guide, example, or API reference page by path or modal.com/docs URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=modal%2Fget-doc#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=modal%2Fget-doc#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "modal/get-doc", "path": "guide/gpu"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('modal/get-doc', {'path': 'guide/gpu'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("modal/get-doc", {
  "path": "guide/gpu"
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
	result, err := c.Run(ctx, "modal/get-doc", sandbase.Params{
		"path": "guide/gpu",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/modal/get-doc` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `path` | string | yes | Relative Modal docs path (e.g. 'guide/gpu', 'guide/sandboxes', 'reference/modal.App') or full https://modal.com/docs/... URL.  |

## Details

This API retrieves a specific Modal documentation page formatted as clean Markdown along with extracted section headings and metadata. It requires a single path parameter, which accepts either a relative documentation path or a full Modal docs URL. The response includes the page title, raw content, and canonical URLs.

### Use cases

- Injecting specific Modal guide content into an LLM prompt for context-aware code generation.
- Displaying Modal API reference documentation inside an internal engineering portal.
- Parsing extracted headings to build a dynamic table of contents for documentation readers.
- Retrieving the full guide text after locating its path via a search index.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/modal/get-doc" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "guide/gpu"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | Yes | Relative Modal docs path (e.g. 'guide/gpu', 'guide/sandboxes', 'reference/modal.App') or full https://modal.com/docs/... URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content": "# GPU acceleration\n\nModal makes it easy to run your code on [GPUs](/gpu-glossary/readme).\n\nUsing a GPU requires having a valid payment method on file.\n\n[Func...",
  "headings": [
    "GPU acceleration"
  ],
  "markdown_url": "https://modal.com/docs/guide/gpu.md",
  "path": "guide/gpu",
  "title": "GPU acceleration",
  "url": "https://modal.com/docs/guide/gpu"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `content` | Full text of the documentation page formatted as Markdown. |
| `headings[]` | Section title string extracted from the document headers. |
| `markdown_url` | Direct URL pointing to the raw Markdown source file on modal.com. |
| `path` | Relative documentation path identifying the page. |
| `title` | Main title of the documentation page. |
| `url` | Canonical web URL of the rendered documentation page. |

### Notes

- The path parameter accepts either relative paths such as 'guide/gpu' or full URLs like 'https://modal.com/docs/guide/gpu'.
- Use [modal/search-docs](search-docs.md) to query topics and find valid page paths before fetching them with this endpoint.
- The content field preserves standard Markdown syntax including code snippets, lists, and relative internal links.
- Data comes from Modal and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/modal/get-doc.json`](../../../catalog/models/modal/get-doc.json) · Store page: https://www.sandbase.ai/model/modal/get-doc
