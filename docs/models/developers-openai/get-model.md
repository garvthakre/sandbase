# OpenAI developer docs Get Model API: pricing, parameters and code examples

`developers-openai/get-model` · data API · OpenAI developer docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openai-developer-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=developers-openai%2Fget-model#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To check a model's context window, price, cutoff, endpoints or rate limits from OpenAI's own docs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=developers-openai%2Fget-model#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=developers-openai%2Fget-model#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "developers-openai/get-model", "model_param": "gpt-6.3-astra"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('developers-openai/get-model', {'model_param': 'gpt-6.3-astra'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("developers-openai/get-model", {
  "model_param": "gpt-6.3-astra"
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
	result, err := c.Run(ctx, "developers-openai/get-model", sandbase.Params{
		"model_param": "gpt-6.3-astra",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/developers-openai/get-model` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a model page URL on developers.openai.com or platform.openai.com. Pattern: ^https?://.  |
| `model_param` | string |  | Model ID as listed by list_models, e.g. gpt-6-astra, gpt-5, text-embedding-3-small. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]*$.  |

## Details

This API returns technical specifications, supported endpoints, context limits, and rate tiers for a specific OpenAI model. It requires either a model identifier string or an official model documentation URL. Unspecified properties in the source documentation return null.

### Use cases

- Verify maximum input, output, and context token limits before submitting API prompts.
- Check whether a model supports specific endpoints such as Responses, Realtime, or Chat Completions.
- Query organization tier rate limits including requests per minute and tokens per minute.
- Inspect model capabilities such as multimodal inputs, reasoning tokens, and structured outputs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/developers-openai/get-model" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model_param": "gpt-6.3-astra"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `model_param` | string | No | Model ID as listed by list_models, e.g. gpt-6-astra, gpt-5, text-embedding-3-small. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]*$. |
| `url` | string | No | Alternatively a model page URL on developers.openai.com or platform.openai.com. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "context_window": 1050000,
  "default_snapshot": null,
  "description": "Our flagship model for your hardest projects",
  "details": [
    "Input modalities: text, image, audio"
  ],
  "endpoints": [
    {
      "name": "Chat Completions",
      "route": "v1/chat/completions",
      "supported": true
    }
  ],
  "features": [
    "streaming"
  ],
  "id": "gpt-6.3-astra",
  "input_modalities": [
    "text"
  ],
  "knowledge_cutoff": "May 18, 2026",
  "knowledge_cutoff_date": "2026-05-18",
  "markdown_url": "https://developers.openai.com/api/docs/models/gpt-6.3-astra.md",
  "max_input_tokens": 922000,
  "max_output_tokens": 128000,
  "name": "GPT-6.3 Astra",
  "observed_at_ms": 1798477894650,
  "output_modalities": [
    "text"
  ],
  "overview": "**Latest** · State-of-the-art intelligence\nGPT-6.3 Astra is a reasoning model for complex coding, visual design, and research. It can follow your project’s c...",
  "price_per_1m_tokens": {
    "cache_writes": 10,
    "cached_input": 0.4,
    "group": "Text tokens",
    "input": 8,
    "output": 40
  },
  "pricing": [
    {
      "group": "Text tokens",
      "rows": [
        {
          "metric": "Input",
          "price": "$8",
          "unit": "1M tokens",
          "usd": 8
        }
      ]
    }
  ],
  "pricing_notes": [
    "The cache write price covers 30 minutes of retention. A 12-hour cache write costs $20 per million tokens for short-context requests at Standard pricing."
  ],
  "rate_limits": [
    {
      "name": "Standard",
      "rows": [
        {
          "limits": [
            {
              "metric": "RPM",
              "raw": "5,000",
              "value": 5000
            }
          ],
          "tier": "Build"
        }
      ]
    }
  ],
  "reasoning_tokens": true,
  "snapshots": [],
  "tools": [
    "web_search"
  ],
  "url": "https://developers.openai.com/api/docs/models/gpt-6.3-astra"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `context_window` | Total maximum token context length supported by the model. |
| `max_input_tokens` | Maximum number of tokens permitted in the input payload. |
| `max_output_tokens` | Maximum number of generation tokens the model can produce in a response. |
| `knowledge_cutoff_date` | Training cutoff date formatted as YYYY-MM-DD. |
| `endpoints[].supported` | Boolean indicating whether the model can be used with the specified endpoint route. |
| `price_per_1m_tokens.input` | Standard input token rate in USD per one million tokens. |
| `rate_limits[].rows[].tier` | Usage tier name associated with the listed rate limits. |
| `rate_limits[].rows[].limits[].value` | Numeric limit threshold for the metric, such as requests per minute or tokens per minute. |
| `reasoning_tokens` | Boolean indicating whether the model generates and uses internal reasoning tokens. |

### Notes

- Provide either `model_param` (retrievable via [developers-openai/list-models](list-models.md)) or a documentation `url` starting with http:// or https://.
- Values not specified in the documentation return as null, and unrecognized model IDs return a not_found error.
- To retrieve pricing across all models simultaneously, refer to [developers-openai/model-pricing](model-pricing.md).
- Data comes from OpenAI developer docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/developers-openai/get-model.json`](../../../catalog/models/developers-openai/get-model.json) · Store page: https://www.sandbase.ai/model/developers-openai/get-model
