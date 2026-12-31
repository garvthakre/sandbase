# Mistral AI Model Pricing API: pricing, parameters and code examples

`mistral/get-pricing` · data API · Mistral AI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mistral-ai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mistral%2Fget-pricing#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Comparing API pricing across Mistral AI models or checking current token/page/minute rates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mistral%2Fget-pricing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mistral%2Fget-pricing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mistral/get-pricing"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mistral/get-pricing', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mistral/get-pricing", {});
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
	result, err := c.Run(ctx, "mistral/get-pricing", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mistral/get-pricing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Optional case-insensitive filter matched against model name, slug, or family (e.g. Mistral Large 4, OCR, Voxtral).  |
| `family` | string |  | Optional case-insensitive model family filter (e.g. Generalist, OCR, Audio, Embedding).  |

## Details

This API returns current pricing tables for Mistral AI models, detailing rates for standard input, cached input, and output tokens. Requests can be submitted without parameters to retrieve all models, or filtered using optional model family and text query arguments.

### Use cases

- Estimate inference expenses for planned token volumes across different Mistral AI models.
- Display up-to-date token and page rates within internal billing tools or cost calculators.
- Identify the most cost-effective model family for specific workloads such as general text generation or OCR.
- Audit rate differences between standard prompt tokens and cached prompt tokens.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mistral/get-pricing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `family` | string | No | Optional case-insensitive model family filter (e.g. Generalist, OCR, Audio, Embedding). |
| `query` | string | No | Optional case-insensitive filter matched against model name, slug, or family (e.g. Mistral Large 4, OCR, Voxtral). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 32,
  "items": [
    {
      "cached_input": "$0.03 (0.0255€) /M Tokens",
      "doc_url": "https://docs.mistral.ai/models/zai-glm-5-3-flash",
      "family": "Generalist models",
      "input": "$0.15 (0.1275€) /M Tokens",
      "model": "GLM 5.3 Flash",
      "output": "$0.5 (0.425€) /M Tokens",
      "slug": "zai-glm-5-3-flash"
    }
  ],
  "source_url": "https://docs.mistral.ai/inference/pricing.md"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_count` | Total number of model pricing items returned in the response. |
| `items[].model` | Display name of the model. |
| `items[].slug` | Unique model identifier string used in documentation and API calls. |
| `items[].family` | Category the model belongs to, such as Generalist models, OCR, or Audio. |
| `items[].input` | Standard input rate formatted with currency symbols and token units. |
| `items[].cached_input` | Discounted rate for cached input tokens formatted with currency symbols and token units. |
| `items[].output` | Generated output rate formatted with currency symbols and token units. |
| `items[].doc_url` | URL to the model's official documentation page. |
| `source_url` | URL of the raw documentation source file where the pricing data originated. |

### Notes

- The optional 'family' and 'query' parameters are case-insensitive and can be used individually or combined.
- Rate values are provided as formatted strings containing both USD and EUR equivalents alongside the unit basis.
- Use the model slug with [mistral/get-model](get-model.md) to view context limits and capabilities alongside pricing data.
- Data comes from Mistral AI and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mistral/get-pricing.json`](../../../catalog/models/mistral/get-pricing.json) · Store page: https://www.sandbase.ai/model/mistral/get-pricing
