# Unity Engine Docs, Releases & Packages Get Doc Index API: pricing, parameters and code examples

`unity/get-doc-index` · data API · Unity Engine Docs, Releases & Packages · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/unity-engine-docs-releases-packages.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=unity%2Fget-doc-index#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Listing Markdown documentation guides and URLs within a specific Unity documentation product.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=unity%2Fget-doc-index#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=unity%2Fget-doc-index#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "unity/get-doc-index", "product": "ai"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('unity/get-doc-index', {'product': 'ai'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("unity/get-doc-index", {
  "product": "ai"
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
	result, err := c.Run(ctx, "unity/get-doc-index", sandbase.Params{
		"product": "ai",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/unity/get-doc-index` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum doc entries to return (default 50, max 200).  |
| `query` | string |  | Optional case-insensitive filter across guide title, section, and description.  |
| `product` | string | yes | Unity docs product slug from list_doc_products (e.g. 'ai', 'analytics').  |

## Details

This API retrieves the index of available documentation guides for a specified Unity product using its product slug. It returns Markdown guide URLs, titles, section names, and descriptions, along with metadata about the source documentation index.

### Use cases

- Locate direct Markdown URLs for guides within a specific Unity documentation product.
- Search for documentation guides related to a specific topic or feature using keywords.
- Build an internal search or index for Unity product manuals like Unity AI or Analytics.
- Extract structured documentation links for ingestion into an LLM or retrieval-augmented generation (RAG) pipeline.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/unity/get-doc-index" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product": "ai"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum doc entries to return (default 50, max 200). |
| `product` | string | Yes | Unity docs product slug from list_doc_products (e.g. 'ai', 'analytics'). |
| `query` | string | No | Optional case-insensitive filter across guide title, section, and description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "description": "Manage Unity's AI features for all projects in your Unity organization from the Unity Dashboard.",
      "section": "Manage AI tools in the Unity Dashboard",
      "title": "Configure Unity's AI settings",
      "url": "https://docs.unity.com/en-us/ai/unity-dashboard/ai-settings.md"
    }
  ],
  "product": "ai",
  "source_url": "https://docs.unity.com/en-us/ai/llms.txt",
  "title": "Unity AI"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product` | The unique product slug identifying the Unity documentation set, such as 'ai'. |
| `title` | The human-readable display name of the Unity documentation product. |
| `source_url` | The full URL to the original llms.txt index file hosted on Unity's documentation site. |
| `items` | An array containing the individual documentation guide entries. |
| `items[].title` | The title of the specific documentation guide. |
| `items[].section` | The section or category grouping that the guide belongs to within the product manual. |
| `items[].description` | A summary explaining the contents and purpose of the guide. |
| `items[].url` | The direct HTTPS URL pointing to the guide's source Markdown file. |

### Notes

- Valid product slugs can be discovered using the [unity/list-doc-products](list-doc-products.md) endpoint.
- The `limit` parameter defaults to 50 and accepts a maximum of 200 entries.
- The optional `query` parameter performs a case-insensitive search across guide titles, sections, and descriptions.
- Data comes from Unity Engine Docs, Releases & Packages and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/unity/get-doc-index.json`](../../../catalog/models/unity/get-doc-index.json) · Store page: https://www.sandbase.ai/model/unity/get-doc-index
