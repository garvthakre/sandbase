# OpenArt AI Art & Prompt Catalog Model Details API: pricing, parameters and code examples

`openart/get-model` · data API · OpenArt AI Art & Prompt Catalog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openart-ai-art-prompt-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openart%2Fget-model#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Reading full details, usage steps, and FAQs for a specific AI model on OpenArt.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openart%2Fget-model#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openart%2Fget-model#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openart/get-model", "slug": "muse-image-2"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openart/get-model', {'slug': 'muse-image-2'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openart/get-model", {
  "slug": "muse-image-2"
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
	result, err := c.Run(ctx, "openart/get-model", sandbase.Params{
		"slug": "muse-image-2",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/openart/get-model` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full openart.ai model URL (e.g. 'https://openart.ai/ai-model/flux-3-image/').  |
| `slug` | string |  | Model slug under /ai-model/ (e.g. 'flux-3-image').  |

## Details

This API retrieves metadata and documentation for a specific AI model listed on OpenArt. It accepts either the model's path slug or its full URL and returns parsed page content including descriptions, workflow steps, frequently asked questions, headings, and breadcrumbs.

### Use cases

- Displaying step-by-step model setup guides inside creative workflow applications.
- Populating search directories with structured FAQs and model capability descriptions.
- Tracking release dates and capability updates across generative AI models.
- Indexing section headings and breadcrumbs to build navigational site maps.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openart/get-model" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "muse-image-2"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | No | Model slug under /ai-model/ (e.g. 'flux-3-image'). |
| `url` | string | No | Full openart.ai model URL (e.g. 'https://openart.ai/ai-model/flux-3-image/'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "breadcrumbs": [
    "Home"
  ],
  "date_modified": "2026-12-24T09:24:33.939Z",
  "date_published": "2026-12-24T09:24:33.939Z",
  "description": "Combine up to 10 reference images, edit in plain words, and make realistic pictures in 2K with Muse Image 2, the Meta Muse Image model, on OpenArt.",
  "faqs": [
    {
      "answer": "Muse Image 2 is an AI image model from Meta Superintelligence Labs that makes pictures from a text prompt and up to 10 reference images. Muse Image 2 also ed...",
      "question": "What is Muse Image 2?"
    }
  ],
  "headings": [
    "Muse Image 2"
  ],
  "how_to_steps": [
    {
      "name": "Pick the model",
      "text": "Open OpenArt's AI image generator and choose Muse Image 2 from the model menu."
    }
  ],
  "name": "Muse Image 2 on OpenArt - Meta AI Image Generator & Editor",
  "slug": "muse-image-2",
  "url": "https://openart.ai/ai-model/muse-image-2/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The full title of the model's page on OpenArt. |
| `slug` | The unique URL identifier string for the model under the /ai-model/ path. |
| `description` | A summary of the model's features and generation capabilities. |
| `date_published` | The original publication timestamp in ISO 8601 format. |
| `breadcrumbs[]` | Ordered hierarchical navigation labels leading to the model page. |
| `headings[]` | Section headers extracted directly from the model page body. |
| `how_to_steps[].name` | The label for an individual step in the model usage workflow. |
| `how_to_steps[].text` | The instructional text describing how to complete a specific usage step. |
| `faqs[].question` | The question string from the page's FAQ schema. |
| `faqs[].answer` | The text answer addressing the corresponding FAQ question. |

### Notes

- You can query a model using either its short 'slug' or its full OpenArt 'url'.
- Model slugs can be discovered using the [openart/list-models](list-models.md) endpoint.
- Timestamps in 'date_published' and 'date_modified' are returned in UTC ISO 8601 format.
- Data comes from OpenArt AI Art & Prompt Catalog and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openart/get-model.json`](../../../catalog/models/openart/get-model.json) · Store page: https://www.sandbase.ai/model/openart/get-model
