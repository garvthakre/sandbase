# xAI Model Catalog API: pricing, parameters and code examples

`x-ai/list-models` · data API · xAI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/xai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=x-ai%2Flist-models#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To list current Grok API models, compare context windows and prices, or find which model xAI recommends for a task.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=x-ai%2Flist-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=x-ai%2Flist-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "x-ai/list-models"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('x-ai/list-models', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("x-ai/list-models", {});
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
	result, err := c.Run(ctx, "x-ai/list-models", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/x-ai/list-models` with the body above minus `model`.

## Details

Returns the catalog of xAI models, including text, image, video, and voice models. It provides context window capacities, token rate tiers, recommended models by task, and the current knowledge cutoff date. The request takes no parameters.

### Use cases

- Find the recommended Grok model for a specific task such as code or chat.
- Compare context window token limits across available text models.
- Inspect prompt token threshold tiers and rate metrics across long-context models.
- Check deprecation status and availability for voice and media generation models.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/x-ai/list-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "imagine": [
    {
      "model": "grok-imagine-image",
      "price_usd": 0.02,
      "raw": "$0.02 / image",
      "unit": "image"
    }
  ],
  "knowledge_cutoff": "The knowledge cut-off date of Grok 4.7 is May 2026.",
  "markdown_url": "https://docs.grok.com/developers/models.md",
  "observed_at_ms": 1798475068643,
  "recommendations": [
    {
      "recommended": "Grok 4.7",
      "url": "https://docs.grok.com/developers/models/grok-4.7",
      "use_case": "Code"
    }
  ],
  "text_models": [
    {
      "context_window_raw": "500k",
      "context_window_tokens": 500000,
      "model": "grok-4.7",
      "tiers": [
        {
          "cached_input_usd_per_mtok": 0.5,
          "input_usd_per_mtok": 2,
          "output_usd_per_mtok": 6,
          "prompt_tokens": "< 200k prompt tokens"
        }
      ]
    }
  ],
  "url": "https://docs.grok.com/developers/models",
  "voice": [
    {
      "deprecated": false,
      "mode": "Speech to Speech (grok-voice-3.0)",
      "model": "grok-voice-3.0",
      "raw": "$0.08 / min ($4.80 / hr); $0.004 / text input"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `text_models[].model` | Identifier string of the text model. |
| `text_models[].context_window_tokens` | Maximum context window capacity expressed as an integer count of tokens. |
| `text_models[].tiers[].prompt_tokens` | Prompt token length condition defining the threshold for that pricing tier. |
| `recommendations[].use_case` | Task category for the recommendation, such as Code, Chat, or Images. |
| `recommendations[].recommended` | Name of the model suggested for the corresponding use case. |
| `imagine[].model` | Model identifier for image or video generation tasks. |
| `voice[].deprecated` | Boolean flag indicating whether the voice mode or model is deprecated. |
| `knowledge_cutoff` | Statement describing the information cutoff date for the latest model lineup. |
| `observed_at_ms` | Timestamp in Unix milliseconds when the model catalog data was recorded. |

### Notes

- The request body and parameters are empty.
- Media generation and voice entries report metrics by specific units such as per image or per second rather than token counts.
- For details on a single model's supported modalities, capabilities, and limits, use [x-ai/get-model](get-model.md).
- Data comes from xAI and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/x-ai/list-models.json`](../../../catalog/models/x-ai/list-models.json) · Store page: https://www.sandbase.ai/model/x-ai/list-models
