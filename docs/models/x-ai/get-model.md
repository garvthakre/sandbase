# xAI Model Details API: pricing, parameters and code examples

`x-ai/get-model` · data API · xAI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/xai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=x-ai%2Fget-model#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To answer what a specific Grok model supports (modalities, tools, reasoning, context, regions, rate limits) or costs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=x-ai%2Fget-model#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=x-ai%2Fget-model#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "x-ai/get-model", "url": "https://docs.grok.com/developers/models/grok-4.7"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('x-ai/get-model', {'url': 'https://docs.grok.com/developers/models/grok-4.7'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("x-ai/get-model", {
  "url": "https://docs.grok.com/developers/models/grok-4.7"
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
	result, err := c.Run(ctx, "x-ai/get-model", sandbase.Params{
		"url": "https://docs.grok.com/developers/models/grok-4.7",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/x-ai/get-model` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A docs.grok.com/developers/models/{model} URL (docs.x.ai also accepted).  |
| `model_param` | string |  | Model page slug, e.g. `grok-4.7` or `speech-to-speech`.  |

## Details

This API retrieves technical specifications, capabilities, and operational limits for a single Grok model page. It accepts either a model slug or a direct documentation URL to return metadata, context window limits, supported regions, and pricing tables.

### Use cases

- Look up the context window limit and supported input/output modalities for a specific Grok model.
- Check regional deployment availability before provisioning model requests.
- Extract default rate limits such as requests per second and tokens per minute for system throttling.
- Retrieve input, cached input, and output pricing tiers per million tokens for cost estimation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/x-ai/get-model" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://docs.grok.com/developers/models/grok-4.7"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `model_param` | string | No | Model page slug, e.g. `grok-4.7` or `speech-to-speech`. |
| `url` | string | No | A docs.grok.com/developers/models/{model} URL (docs.x.ai also accepted). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "aliases": [
    "grok-4.7-latest"
  ],
  "context_window_tokens": 500000,
  "description": "SpaceXSI's frontier model for coding, agentic tasks, and knowledge work.",
  "facts": [
    {
      "label": "Modalities",
      "section": "At a glance",
      "value": "text, image → text"
    }
  ],
  "markdown_url": "https://docs.grok.com/developers/models/grok-4.7.md",
  "modalities": "text, image → text",
  "model": "grok-4.7",
  "model_name": "grok-4.7",
  "observed_at_ms": 1798477934160,
  "regions": [
    "us-east-1"
  ],
  "tables": [
    {
      "columns": [
        "Type"
      ],
      "rows": [
        [
          "Input"
        ]
      ],
      "section": "Pricing"
    }
  ],
  "title": "Grok 4.7",
  "url": "https://docs.grok.com/developers/models/grok-4.7"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `model` | The unique identifier slug for the model. |
| `aliases[]` | Alternative alias names that point to this model version, such as latest tags. |
| `context_window_tokens` | Maximum supported token context window size as an integer. |
| `modalities` | String describing the accepted input and generated output types, such as text or image. |
| `regions[]` | Cloud provider region identifiers where the model is hosted. |
| `facts[].label` | The name or category of a documented model property in the facts list. |
| `facts[].value` | The text description or numeric metric associated with the fact label. |
| `tables[].section` | The heading category for the structured data table, such as Pricing or Rate limits. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the model page was fetched. |

### Notes

- You can identify the target model by passing either a model slug in `model_param` or a full URL in `url`.
- Works across text, image generation (Imagine), and voice/audio model entries.
- To discover available model identifiers across the entire catalog, query [x-ai/list-models](list-models.md), or check broader platform rates via [x-ai/model-pricing](model-pricing.md).
- Data comes from xAI and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/x-ai/get-model.json`](../../../catalog/models/x-ai/get-model.json) · Store page: https://www.sandbase.ai/model/x-ai/get-model
