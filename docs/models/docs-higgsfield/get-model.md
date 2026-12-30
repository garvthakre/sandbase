# Higgsfield API Docs Get Model API: pricing, parameters and code examples

`docs-higgsfield/get-model` · data API · Higgsfield API Docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/higgsfield-api-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=docs-higgsfield%2Fget-model#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To build or check a Higgsfield API request for a specific model: which endpoints a family offers, and the exact parameters, allowed values and defaults a workflow accepts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=docs-higgsfield%2Fget-model#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=docs-higgsfield%2Fget-model#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "docs-higgsfield/get-model", "model_param": "kling-3"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('docs-higgsfield/get-model', {'model_param': 'kling-3'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("docs-higgsfield/get-model", {
  "model_param": "kling-3"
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
	result, err := c.Run(ctx, "docs-higgsfield/get-model", sandbase.Params{
		"model_param": "kling-3",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/docs-higgsfield/get-model` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `workflow` | string |  | Workflow slug from the family's workflows, e.g. pro-text-to-video.  |
| `model_param` | string | yes | Model family slug from list_models (e.g. kling-3), a model/workflow path (kling-3/pro-text-to-video) or a model docs URL.  |

## Details

This API retrieves documentation and technical specifications for a specific Higgsfield model family or individual workflow. It requires a model identifier and can optionally take a workflow slug or combined path to inspect request schemas and parameter definitions. The returned data includes documentation URLs, endpoints, HTTP methods, and workflow listings.

### Use cases

- Look up all available API endpoints and workflows supported by a specific model family like Kling 3.0.
- Retrieve the full request JSON schema, parameter requirements, and defaults for a specific workflow.
- Find the exact HTTP submission URL and method needed to call a video generation endpoint.
- Validate model and workflow slugs against current documentation before executing generation tasks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/docs-higgsfield/get-model" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model_param": "kling-3"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `model_param` | string | Yes | Model family slug from list_models (e.g. kling-3), a model/workflow path (kling-3/pro-text-to-video) or a model docs URL. |
| `workflow` | string | No | Workflow slug from the family's workflows, e.g. pro-text-to-video. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "description": "Generate videos with Standard, Pro, 4K and Turbo workflow variants.",
  "markdown_url": "https://docs.higgsfield.ai/docs/models/kling-3.md",
  "name": "Kling 3.0",
  "observed_at_ms": 1798475329450,
  "slug": "kling-3",
  "url": "https://docs.higgsfield.ai/docs/models/kling-3",
  "workflow": null,
  "workflow_count": 8,
  "workflows": [
    {
      "endpoint": "/kling-video/v3.0/4k/text-to-video",
      "markdown_url": "https://docs.higgsfield.ai/docs/models/kling-3/4k-text-to-video.md",
      "method": "POST",
      "name": "4K · Text to video",
      "path": "models/kling-3/4k-text-to-video",
      "slug": "4k-text-to-video",
      "url": "https://docs.higgsfield.ai/docs/models/kling-3/4k-text-to-video"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The display name of the model family. |
| `slug` | The unique URL-friendly identifier for the model family. |
| `description` | A summary of the model family's capabilities and available workflow tiers. |
| `workflow_count` | The total number of distinct workflows available within this model family. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the documentation was recorded. |
| `workflows[].name` | The display name of the specific workflow variant. |
| `workflows[].slug` | The unique identifier slug for the workflow. |
| `workflows[].endpoint` | The relative HTTP path used to execute the workflow. |
| `workflows[].method` | The HTTP method required for submitting requests to the endpoint, such as POST. |
| `workflows[].path` | The documentation route path for the individual workflow. |

### Notes

- The `model_param` field accepts a standalone family slug, a documentation URL, or a combined path in `model/workflow` format.
- To discover valid model slugs before querying this endpoint, use [docs-higgsfield/list-models](list-models.md).
- If only a model is requested, the `workflow` field returns `null`; providing a workflow slug populates full parameter schemas and usage notes.
- Data comes from Higgsfield API Docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/docs-higgsfield/get-model.json`](../../../catalog/models/docs-higgsfield/get-model.json) · Store page: https://www.sandbase.ai/model/docs-higgsfield/get-model
