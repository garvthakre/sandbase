# Mistral AI Model Details API: pricing, parameters and code examples

`mistral/get-model` · data API · Mistral AI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mistral-ai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mistral%2Fget-model#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Getting exact API model IDs, context window, pricing, and supported features for a known Mistral model slug.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mistral%2Fget-model#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mistral%2Fget-model#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mistral/get-model", "slug": "mistral-large-4-0"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mistral/get-model', {'slug': 'mistral-large-4-0'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mistral/get-model", {
  "slug": "mistral-large-4-0"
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
	result, err := c.Run(ctx, "mistral/get-model", sandbase.Params{
		"slug": "mistral-large-4-0",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mistral/get-model` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `slug` | string | yes | Mistral model slug or docs.mistral.ai model URL (e.g. mistral-large-4-0, codestral-25-08).  |

## Details

This API returns complete technical specifications, capabilities, and documentation for a single Mistral AI model. It requires a model slug or documentation URL in the request. The returned data includes exact API model IDs, context window limits, supported modalities, capability tags, and full Markdown documentation.

### Use cases

- Look up exact API model identifier strings to configure model routing in client SDKs.
- Verify supported input and output modalities, such as text or image, prior to sending payloads.
- Check whether a model supports specific capabilities like function calling or structured outputs.
- Ingest technical specifications and model documentation into internal developer portals.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mistral/get-model" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "mistral-large-4-0"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | Yes | Mistral model slug or docs.mistral.ai model URL (e.g. mistral-large-4-0, codestral-25-08). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "aliases": [
    "mistral-large-4-0"
  ],
  "api_model_ids": [
    "mistral-large-4"
  ],
  "context_window": "1M tokens",
  "description": "Open-weight hybrid instruct-and-reasoning MoE with multimodal input; unifies instruction, reasoning, and agentic capabilities in a single model, state-of-the...",
  "doc_url": "https://docs.mistral.ai/models/mistral-large-4-0",
  "features": [
    "Structured Outputs"
  ],
  "input_modalities": [
    "Text"
  ],
  "license": "Mistral Ecosystem Open-Weight",
  "markdown": "# Mistral Large 4\n\nSource: /models/mistral-large-4-0\n\n> Open-weight hybrid instruct-and-reasoning MoE with multimodal input; unifies instruction, reasoning, ...",
  "name": "Mistral Large 4",
  "output_modalities": [
    "Reasoning"
  ],
  "pricing": [
    {
      "eur": "0.595€",
      "price_type": "Input",
      "unit": "/M Tokens",
      "usd": "$0.7"
    }
  ],
  "released": "2026-10-05",
  "slug": "mistral-large-4-0",
  "source_url": "https://docs.mistral.ai/models/mistral-large-4-0.md",
  "status": "GA",
  "version": "v26.10"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `api_model_ids[]` | List of string identifiers accepted when invoking this model through the Mistral API. |
| `context_window` | Maximum token limit supported by the model, formatted as a string (such as '1M tokens'). |
| `features[]` | Specific functional capabilities supported by the model, such as 'Function Calling' or 'Structured Outputs'. |
| `input_modalities[]` | Types of input data the model can process, such as 'Text' or 'Image'. |
| `output_modalities[]` | Types of output generated by the model, such as 'Text' or 'Reasoning'. |
| `pricing[].price_type` | Billing category for the token tier, such as 'Input', 'Cached input', or 'Output'. |
| `pricing[].unit` | Measurement unit for the price entry, such as '/M Tokens'. |
| `released` | Release date of the model in YYYY-MM-DD format. |
| `status` | Current availability lifecycle state of the model, such as 'GA'. |
| `markdown` | Full documentation text for the model rendered as a Markdown string. |

### Notes

- The `slug` parameter accepts either a standard identifier like `mistral-large-4-0` or a full documentation URL path.
- To find valid model slugs to query with this endpoint, use [mistral/list-models](list-models.md).
- For dedicated pricing comparisons across models, see [mistral/get-pricing](get-pricing.md).
- Data comes from Mistral AI and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mistral/get-model.json`](../../../catalog/models/mistral/get-model.json) · Store page: https://www.sandbase.ai/model/mistral/get-model
