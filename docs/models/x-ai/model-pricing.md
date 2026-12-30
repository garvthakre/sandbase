# xAI Model Pricing API: pricing, parameters and code examples

`x-ai/model-pricing` · data API · xAI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/xai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=x-ai%2Fmodel-pricing#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To answer what a Grok model, tool call, batch request or storage costs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=x-ai%2Fmodel-pricing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=x-ai%2Fmodel-pricing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "x-ai/model-pricing"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('x-ai/model-pricing', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("x-ai/model-pricing", {});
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
	result, err := c.Run(ctx, "x-ai/model-pricing", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/x-ai/model-pricing` with the body above minus `model`.

## Details

This API returns the structured pricing catalog for Grok models, tools, and developer features from xAI. It provides token rates by context tier, image and video generation costs, voice processing rates, tool call fees, and batch processing discounts. The endpoint requires no request parameters.

### Use cases

- Estimate inference expenses for Grok text models based on expected input, output, and cached token volume.
- Calculate overhead costs for server-side tool invocations such as web search, X search, and code execution.
- Assess cost differences between real-time inference and asynchronous batch processing.
- Audit generation rates for multimodal services including speech-to-speech, transcription, and image generation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/x-ai/model-pricing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "batch_discounts": [
    {
      "discount": "20% off standard rates",
      "models": [
        "grok-4.7"
      ],
      "percent": 20
    }
  ],
  "imagine": [
    {
      "model": "grok-imagine-image",
      "price_usd": 0.02,
      "raw": "$0.02 / image",
      "unit": "image"
    }
  ],
  "markdown_url": "https://docs.grok.com/developers/pricing.md",
  "observed_at_ms": 1798475071344,
  "other_tables": [
    {
      "headers": [
        ""
      ],
      "heading": "Batch API pricing",
      "rows": [
        [
          "Token pricing"
        ]
      ]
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
  "tools": [
    {
      "cost_per_1k_calls_usd": 5,
      "cost_raw": "$5",
      "description": "Search the internet and browse web pages",
      "tool": "Web Search",
      "tool_names": [
        "web_search"
      ]
    }
  ],
  "url": "https://docs.grok.com/developers/pricing",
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
| `text_models[].model` | Identifier name of the text completion or chat model. |
| `text_models[].context_window_tokens` | Maximum context window capacity represented as an integer number of tokens. |
| `text_models[].tiers[].input_usd_per_mtok` | Cost in USD per one million standard input tokens for the context tier. |
| `text_models[].tiers[].cached_input_usd_per_mtok` | Cost in USD per one million cached input tokens for the context tier. |
| `tools[].cost_per_1k_calls_usd` | Cost in USD for 1,000 server-side executions of the specified tool. |
| `tools[].tool_names[]` | API parameter names used to invoke the tool in request payloads. |
| `imagine[].price_usd` | Cost in USD per single unit (such as per image or per second of video). |
| `batch_discounts[].percent` | Percentage discount applied to standard rates when processed via the Batch API. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the pricing data was observed. |

### Notes

- Requests require an empty JSON object with no query parameters or request body fields.
- Additional pricing specifications, such as priority processing or endpoint tiers, are provided as raw rows and headers in `other_tables`.
- Cross-reference model identifiers with [x-ai/list-models](list-models.md) or [x-ai/get-model](get-model.md) to verify availability.
- Data comes from xAI and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/x-ai/model-pricing.json`](../../../catalog/models/x-ai/model-pricing.json) · Store page: https://www.sandbase.ai/model/x-ai/model-pricing
