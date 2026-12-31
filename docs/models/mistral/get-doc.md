# Mistral AI Documentation Content API: pricing, parameters and code examples

`mistral/get-doc` · data API · Mistral AI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mistral-ai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mistral%2Fget-doc#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading the full Markdown content of a Mistral AI documentation page discovered via search_docs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mistral%2Fget-doc#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mistral%2Fget-doc#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mistral/get-doc", "path": "admin/billing-usage/studio-pricing"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mistral/get-doc', {'path': 'admin/billing-usage/studio-pricing'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mistral/get-doc", {
  "path": "admin/billing-usage/studio-pricing"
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
	result, err := c.Run(ctx, "mistral/get-doc", sandbase.Params{
		"path": "admin/billing-usage/studio-pricing",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mistral/get-doc` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `path` | string | yes | Relative docs.mistral.ai path or full URL (e.g. admin/billing-usage/studio-pricing).  |

## Details

The Mistral AI Get Doc API retrieves the full Markdown content and metadata of a specific Mistral AI documentation page. It requires a single input specifying either the relative path on docs.mistral.ai or the full URL. The response includes the page title, description, outline headings, web URLs, and complete Markdown body.

### Use cases

- Loading the full body of a documentation page discovered through a search query.
- Extracting section headings to build a table of contents or navigate long documentation topics.
- Feeding raw Markdown documentation directly into an LLM context window or RAG pipeline.
- Retrieving source links to reference or display canonical documentation pages in external tools.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mistral/get-doc" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "admin/billing-usage/studio-pricing"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | Yes | Relative docs.mistral.ai path or full URL (e.g. admin/billing-usage/studio-pricing). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content": "# Studio Pricing\n\nSource: /admin/billing-usage/studio-pricing\n\n> Self-serve prices for Studio features on Mistral Cloud: per-execution Workflows rates, how e...",
  "description": "Self-serve prices for Studio features on Mistral Cloud: per-execution Workflows rates, how executions are counted, and how usage draws on your monthly includ...",
  "doc_url": "https://docs.mistral.ai/admin/billing-usage/studio-pricing",
  "headings": [
    "Workflows pricing"
  ],
  "path": "admin/billing-usage/studio-pricing",
  "source_url": "https://docs.mistral.ai/admin/billing-usage/studio-pricing.md",
  "title": "Studio Pricing"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `content` | The full body text of the documentation page formatted in raw Markdown. |
| `description` | A short summary or excerpt describing the content of the documentation page. |
| `doc_url` | The full canonical URL pointing to the web version of the documentation page. |
| `headings[]` | An array of strings representing the primary section headers found within the page. |
| `path` | The relative path of the documentation page on docs.mistral.ai. |
| `source_url` | The direct URL to the raw Markdown source file for the documentation page. |
| `title` | The main title of the documentation page as a plain string. |

### Notes

- The `path` parameter accepts either relative paths such as `admin/billing-usage/studio-pricing` or complete documentation URLs.
- To find relevant page paths before fetching their contents, use [mistral/search-docs](search-docs.md).
- Pricing specifics mentioned in returned documentation can be cross-referenced with structured model data from [mistral/get-pricing](get-pricing.md).
- Data comes from Mistral AI and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mistral/get-doc.json`](../../../catalog/models/mistral/get-doc.json) · Store page: https://www.sandbase.ai/model/mistral/get-doc
