# Higgsfield API Docs List Models API: pricing, parameters and code examples

`docs-higgsfield/list-models` · data API · Higgsfield API Docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/higgsfield-api-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=docs-higgsfield%2Flist-models#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To see which models the Higgsfield API documents (Kling, Seedance, Wan, MiniMax, SOUL, Recraft and more) before choosing one.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=docs-higgsfield%2Flist-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=docs-higgsfield%2Flist-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "docs-higgsfield/list-models"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('docs-higgsfield/list-models', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("docs-higgsfield/list-models", {});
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
	result, err := c.Run(ctx, "docs-higgsfield/list-models", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/docs-higgsfield/list-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Case-insensitive model or family name text matched against slug, name and description, e.g. seedance, soul or kling.  |
| `url` | string |  | A catalog page URL (https://docs.higgsfield.ai/docs/models/video-generation or image-generation); selects that category. Pattern: ^https?://.  |
| `vendor` | string |  | Exact vendor, case-insensitive, e.g. Kling.  |
| `category` | string |  | Only this catalog (fetches one page instead of two).  |

## Details

This API retrieves model families documented across Higgsfield's image and video generation catalogs. It returns metadata including family slugs, display names, vendor associations, descriptions, and workflow counts. Requests can be sent empty to fetch all models or filtered by category, vendor, URL, or a text query.

### Use cases

- List all available video and image generation model families before selecting one to invoke.
- Filter models by vendor name, such as ByteDance or Meta, to review specific provider offerings.
- Search model descriptions and names for specific features like motion transfer or restyling.
- Retrieve model slugs to pass into [docs-higgsfield/get-model](get-model.md) for full workflow and schema details.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/docs-higgsfield/list-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Only this catalog (fetches one page instead of two). |
| `q` | string | No | Case-insensitive model or family name text matched against slug, name and description, e.g. seedance, soul or kling. |
| `url` | string | No | A catalog page URL (https://docs.higgsfield.ai/docs/models/video-generation or image-generation); selects that category. Pattern: ^https?://. |
| `vendor` | string | No | Exact vendor, case-insensitive, e.g. Kling. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "catalogs": [
    {
      "category": "video",
      "declared_entries": 84,
      "declared_families": 26,
      "source_url": "https://docs.higgsfield.ai/docs/models/video-generation.md"
    }
  ],
  "category": null,
  "count": 41,
  "models": [
    {
      "category": "video",
      "description": "Generate 720p video from text or references, edit a clip or extend it by 4–30 seconds.",
      "markdown_url": "https://docs.higgsfield.ai/docs/models/muse-video-2-0.md",
      "name": "Muse Video 2.0",
      "slug": "muse-video-2-0",
      "url": "https://docs.higgsfield.ai/docs/models/muse-video-2-0",
      "vendor": "Meta",
      "workflow_count": 4
    }
  ],
  "observed_at_ms": 1798475329424,
  "q": null,
  "total": 41,
  "vendor": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `catalogs[].category` | The generation category covered by the catalog page, such as video or image. |
| `catalogs[].declared_entries` | The total count of model entries reported on the source catalog page. |
| `catalogs[].declared_families` | The total count of distinct model families reported on the source catalog page. |
| `count` | The number of model objects returned in the current response. |
| `total` | The total number of matching models available across the queried catalogs. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the catalog data was captured. |
| `models[].slug` | The unique identifier string for the model family, used in detailed documentation lookups. |
| `models[].name` | The human-readable display name of the model family. |
| `models[].vendor` | The company or organization that created or provided the model. |
| `models[].workflow_count` | The number of distinct documented workflows available for the model family. |

### Notes

- Setting the category parameter (e.g., 'video') limits the search to a single catalog page instead of parsing both video and image docs.
- The 'q' parameter performs case-insensitive substring matching against model slugs, names, and descriptions.
- You can retrieve detailed schema and parameter definitions for any returned model by passing its slug to [docs-higgsfield/get-model](get-model.md).
- Data comes from Higgsfield API Docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/docs-higgsfield/list-models.json`](../../../catalog/models/docs-higgsfield/list-models.json) · Store page: https://www.sandbase.ai/model/docs-higgsfield/list-models
