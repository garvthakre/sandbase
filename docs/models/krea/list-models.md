# Krea AI Video & Image Studio Model Catalog API: pricing, parameters and code examples

`krea/list-models` · data API · Krea AI Video & Image Studio · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/krea-ai-video-image-studio.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=krea%2Flist-models#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering supported generative AI models, categories, and API reference doc links on Krea.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=krea%2Flist-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=krea%2Flist-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "krea/list-models"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('krea/list-models', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("krea/list-models", {});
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
	result, err := c.Run(ctx, "krea/list-models", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/krea/list-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum model entries to return (default 30).  |
| `query` | string |  | Optional case-insensitive keyword filter on model title or description.  |
| `category` | string |  | Optional category substring filter (e.g. 'Video', 'Image', '3D', 'Audio').  |

## Details

This API returns a list of Krea AI generative model APIs and documentation links across categories like image, video, 3D, audio, and enhancement. It accepts optional filters for category substring, search keywords, and result counts. The response includes matching documentation entries, titles, descriptions, direct URLs, and total match counts.

### Use cases

- Finding available video, image, or 3D generation model endpoints supported by Krea AI.
- Retrieving documentation links for specific API endpoints to parse their request schemas.
- Filtering Krea AI capabilities by modality using category keywords.
- Checking the total number of documented model APIs in Krea's documentation catalog.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/krea/list-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Optional category substring filter (e.g. 'Video', 'Image', '3D', 'Audio'). |
| `limit` | number | No | Maximum model entries to return (default 30). |
| `query` | string | No | Optional case-insensitive keyword filter on model title or description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "category": "Getting Started",
      "description": "Explore Krea API endpoints for AI image and video generation, including ByteDance Seedance. Find authentication, request schemas, and response examples.",
      "title": "Krea API reference: models, endpoints, and schemas",
      "url": "https://www.krea.ai/docs/api-reference/introduction.md"
    }
  ],
  "returned": 30,
  "total_matched": 189,
  "url": "https://www.krea.ai/docs/_llms/en/model-apis.txt"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of model API and documentation entries matching the query filters. |
| `items[].category` | Category name for the entry, such as 'Getting Started' or 'General'. |
| `items[].description` | Text summary describing the endpoint, model capabilities, and usage. |
| `items[].title` | Title of the endpoint or documentation page. |
| `items[].url` | Absolute URL to the Markdown documentation page for the entry. |
| `returned` | Number of items returned in the current response. |
| `total_matched` | Total count of entries matching the filter criteria across the full dataset. |
| `url` | URL of the raw documentation source file parsed to generate the list. |

### Notes

- The limit parameter controls the maximum number of returned items and defaults to 30.
- The query parameter applies a case-insensitive keyword filter against both the title and description fields.
- The category parameter performs a case-sensitive or substring match on the category name (for example, 'Video', 'Image', or 'General').
- You can fetch the full text of any returned documentation link using [krea/get-doc](get-doc.md).
- Data comes from Krea AI Video & Image Studio and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/krea/list-models.json`](../../../catalog/models/krea/list-models.json) · Store page: https://www.sandbase.ai/model/krea/list-models
