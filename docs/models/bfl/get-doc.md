# Black Forest Labs Documentation Page API: pricing, parameters and code examples

`bfl/get-doc` · data API · Black Forest Labs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/black-forest-labs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bfl%2Fget-doc#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Reading the full Markdown content and section headings of a specific docs.bfl.ai API reference or guide.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bfl%2Fget-doc#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bfl%2Fget-doc#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bfl/get-doc", "path": "quick_start/introduction"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bfl/get-doc', {'path': 'quick_start/introduction'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bfl/get-doc", {
  "path": "quick_start/introduction"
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
	result, err := c.Run(ctx, "bfl/get-doc", sandbase.Params{
		"path": "quick_start/introduction",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bfl/get-doc` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full docs.bfl.ai URL (e.g. 'https://docs.bfl.ai/quick_start/pricing').  |
| `path` | string |  | Documentation path relative to docs.bfl.ai (e.g. 'quick_start/pricing').  |

## Details

The Black Forest Labs Get Doc API retrieves clean Markdown content and section headings for pages hosted on docs.bfl.ai. It requires either a relative documentation path or a full documentation URL as input.

### Use cases

- Load complete API reference pages directly into LLM prompts or context windows.
- Parse guide section titles to build navigational menus or tables of contents.
- Render Black Forest Labs developer documentation within internal developer portals.
- Cache documentation text locally for offline search and technical auditing.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bfl/get-doc" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "quick_start/introduction"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | No | Documentation path relative to docs.bfl.ai (e.g. 'quick_start/pricing'). |
| `url` | string | No | Full docs.bfl.ai URL (e.g. 'https://docs.bfl.ai/quick_start/pricing'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "headings": [
    "Start with FLUX 3"
  ],
  "markdown": "> ## Documentation Index\n> Fetch the complete documentation index at: https://docs.bfl.ml/llms.txt\n> Use this file to discover all available pages before exp...",
  "path": "quick_start/introduction",
  "title": "The frontier of visual intelligence",
  "url": "https://docs.bfl.ai/quick_start/introduction.md"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `headings` | List of major section heading strings extracted from the document. |
| `headings[]` | A section heading title string found within the page body. |
| `markdown` | The full text content of the documentation page formatted in standard Markdown. |
| `path` | The relative documentation path requested without leading slashes or file extensions. |
| `title` | The main title string of the documentation article. |
| `url` | The canonical URL to the raw Markdown source file on docs.bfl.ai. |

### Notes

- Provide either a relative path via `path` (such as `quick_start/introduction`) or a complete docs.bfl.ai address via `url`.
- The returned Markdown includes header blocks, lists, and links preserved from the original docs.bfl.ai documentation source.
- To find relevant paths across the documentation before requesting a specific page, use [bfl/search-docs](search-docs.md).
- Data comes from Black Forest Labs and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bfl/get-doc.json`](../../../catalog/models/bfl/get-doc.json) · Store page: https://www.sandbase.ai/model/bfl/get-doc
