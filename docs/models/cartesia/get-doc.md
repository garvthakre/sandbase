# Cartesia Documentation Page API: pricing, parameters and code examples

`cartesia/get-doc` · data API · Cartesia · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cartesia.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cartesia%2Fget-doc#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading a specific Cartesia guide, model doc, or API overview page by slug or URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cartesia%2Fget-doc#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cartesia%2Fget-doc#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cartesia/get-doc", "path": "get-started/overview"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cartesia/get-doc', {'path': 'get-started/overview'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cartesia/get-doc", {
  "path": "get-started/overview"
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
	result, err := c.Run(ctx, "cartesia/get-doc", sandbase.Params{
		"path": "get-started/overview",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cartesia/get-doc` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `path` | string | yes | Documentation slug (e.g. 'get-started/overview') or full docs.cartesia.ai URL.  |

## Details

This API retrieves a Cartesia documentation page as clean markdown along with structured metadata. It requires a `path` parameter containing either a documentation slug or a full docs.cartesia.ai URL.

### Use cases

- Load full documentation markdown into an LLM context window for answering user questions about Cartesia.
- Display a specific Cartesia integration guide inside an internal developer portal.
- Extract section headings and summaries to build documentation previews and navigation outlines.
- Inspect the official documentation for a page found via [cartesia/search-docs](search-docs.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cartesia/get-doc" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "get-started/overview"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | Yes | Documentation slug (e.g. 'get-started/overview') or full docs.cartesia.ai URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "headings": [
    "Start building"
  ],
  "markdown": "# Welcome to Cartesia\n\n> Cartesia is an AI lab building real-time voice models and agents.\n\nOur models are ranked #1 for speech naturalness and transcription...",
  "slug": "get-started/overview",
  "source_url": "https://docs.cartesia.ai/get-started/overview.md",
  "summary": "Cartesia is an AI lab building real-time voice models and agents.",
  "title": "Welcome to Cartesia"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The main title of the documentation page. |
| `summary` | A brief summary or introductory callout extracted from the page. |
| `slug` | The relative path identifier for the document, such as 'get-started/overview'. |
| `source_url` | The direct URL to the markdown source file on docs.cartesia.ai. |
| `markdown` | The complete page body formatted as clean markdown. |
| `headings[]` | A list of section header titles found in the document, ordered as they appear. |

### Notes

- The `path` parameter accepts either a relative slug like 'get-started/overview' or a full URL targeting docs.cartesia.ai.
- To look up valid slugs by keyword or topic, query [cartesia/search-docs](search-docs.md).
- Data comes from Cartesia and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cartesia/get-doc.json`](../../../catalog/models/cartesia/get-doc.json) · Store page: https://www.sandbase.ai/model/cartesia/get-doc
