# Vercel AI Gateway Model Details API: pricing, parameters and code examples

`vercel/get-ai-gateway-model` · data API · Vercel · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vercel.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vercel%2Fget-ai-gateway-model#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To read details, pricing and usage guidance for a specific AI Gateway model.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vercel%2Fget-ai-gateway-model#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vercel%2Fget-ai-gateway-model#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vercel/get-ai-gateway-model", "model_param": "deepseek/deepseek-v4.1-flash-1214"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vercel/get-ai-gateway-model', {'model_param': 'deepseek/deepseek-v4.1-flash-1214'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vercel/get-ai-gateway-model", {
  "model_param": "deepseek/deepseek-v4.1-flash-1214"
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
	result, err := c.Run(ctx, "vercel/get-ai-gateway-model", sandbase.Params{
		"model_param": "deepseek/deepseek-v4.1-flash-1214",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vercel/get-ai-gateway-model` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a page URL like https://vercel.com/ai-gateway/models/gpt-4o. Pattern: ^https?://.  |
| `max_chars` | number |  | Cut `content` to this many characters.  |
| `model_param` | string |  | Model id like `openai/gpt-4o`, or the page slug like `gpt-4o`.  |

## Details

The Vercel Get Ai Gateway Model API returns technical metadata, token limits, token costs, and full Markdown documentation for a specific model hosted on Vercel AI Gateway. It accepts a full model identifier, a slug, or a direct model page URL. You can also specify an optional character limit to truncate the returned Markdown content.

### Use cases

- Look up context window and maximum output token limits before submitting large prompts.
- Retrieve current input and output rates per million tokens to calculate model execution costs.
- Fetch the Markdown usage guide and parameter reference to display inside developer tooling.
- Check which backend serving providers host a given model identifier.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vercel/get-ai-gateway-model" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model_param": "deepseek/deepseek-v4.1-flash-1214"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Cut `content` to this many characters. |
| `model_param` | string | No | Model id like `openai/gpt-4o`, or the page slug like `gpt-4o`. |
| `url` | string | No | Alternatively a page URL like https://vercel.com/ai-gateway/models/gpt-4o. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chars": 5276,
  "content": "# DeepSeek V4.1 Flash 1214\n\n12/14 snapshot of DeepSeek V4.1 Flash, with stronger long-horizon agent performance, parallel tool calls that shorten end-to-end ...",
  "context_window": 1048576,
  "creator": "deepseek",
  "description": "12/14 snapshot of DeepSeek V4.1 Flash, with stronger long-horizon agent performance, parallel tool calls that shorten end-to-end task time, and improved comp...",
  "id": "deepseek/deepseek-v4.1-flash-1214",
  "input_price_per_million": 0.05,
  "markdown_url": "https://vercel.com/ai-gateway/models/deepseek-v4.1-flash-1214.md",
  "max_output_tokens": 1048576,
  "name": "DeepSeek V4.1 Flash 1214",
  "observed_at_ms": 1798478027031,
  "outline": [
    {
      "anchor": "supported-parameters",
      "level": 2,
      "text": "Supported parameters"
    }
  ],
  "output_price_per_million": 0.22,
  "pricing_text": "$0.05/1M input tokens, $0.22/1M output tokens",
  "providers": [
    "deepseek"
  ],
  "truncated": false,
  "type": "chat",
  "url": "https://vercel.com/ai-gateway/models/deepseek-v4.1-flash-1214"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique model identifier formatted as creator/model-name. |
| `name` | The display name of the model. |
| `type` | The model modality category, such as chat. |
| `context_window` | The maximum input token context length supported by the model. |
| `max_output_tokens` | The maximum number of generation tokens allowed per request. |
| `input_price_per_million` | The cost in dollars per one million input tokens. |
| `output_price_per_million` | The cost in dollars per one million output tokens. |
| `providers[]` | The list of upstream infrastructure providers currently serving this model. |
| `content` | The full or truncated Markdown body extracted from the model's documentation page. |
| `outline[].anchor` | The URL slug identifier for a section heading within the documentation. |

### Notes

- Identify the model using either `model_param` (e.g. `openai/gpt-4o` or bare slug `gpt-4o`) or `url` (e.g. `https://vercel.com/ai-gateway/models/gpt-4o`); unknown models return a `not_found` error.
- Use `max_chars` to truncate the `content` field; the `truncated` boolean field reflects whether the content was cut short.
- To discover available model identifiers across the catalog before querying single details, use [vercel/list-ai-gateway-models](list-ai-gateway-models.md).
- Data comes from Vercel and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vercel/get-ai-gateway-model.json`](../../../catalog/models/vercel/get-ai-gateway-model.json) · Store page: https://www.sandbase.ai/model/vercel/get-ai-gateway-model
