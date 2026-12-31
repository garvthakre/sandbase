# Epoch AI Model Details API: pricing, parameters and code examples

`epoch/get-model` · data API · Epoch AI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/epoch-ai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=epoch%2Fget-model#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Inspecting full training compute, hardware, parameters, cost, and references for a named AI model.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=epoch%2Fget-model#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=epoch%2Fget-model#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "epoch/get-model", "name": "GPT-4.5"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('epoch/get-model', {'name': 'GPT-4.5'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("epoch/get-model", {
  "name": "GPT-4.5"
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
	result, err := c.Run(ctx, "epoch/get-model", sandbase.Params{
		"name": "GPT-4.5",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/epoch/get-model` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string | yes | Model name (exact case-insensitive match or substring, e.g. 'GPT-4.5', 'Llama 3.1-405B').  |

## Details

This API returns detailed compute, cost, accessibility, hardware, and bibliographic metadata for a specific AI model tracked by Epoch AI. It requires a single `name` parameter containing the exact or partial name of the model.

### Use cases

- Look up estimated training FLOPs and dollar costs for frontier AI models.
- Check whether an AI model has open weights or is restricted to API access.
- Retrieve estimated training duration in hours and hardware requirements for AI benchmarking.
- Extract citation links, publication dates, and author lists for academic analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/epoch/get-model" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "GPT-4.5"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `name` | string | Yes | Model name (exact case-insensitive match or substring, e.g. 'GPT-4.5', 'Llama 3.1-405B'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "abstract": "We advance AI capabilities by scaling two complementary paradigms: unsupervised learning and reasoning. These represent two axes of intelligence.\n\nUnsupervis...",
  "active_parameters": null,
  "authors": "Foundational contributors\nAlex Paino, Ali Kamali, Amin Tootoonchian, Andrew Tulloch, Ben Sokolowsky, Clemens Winter, Colin Wei, Daniel Kappler, Daniel Levy, ...",
  "citations": null,
  "confidence": "Likely",
  "country": "United States of America",
  "domain": "Language,Vision,Multimodal",
  "frontier_model": true,
  "hardware_quantity": null,
  "link": "https://openai.com/index/introducing-gpt-4-5/",
  "model": "GPT-4.5",
  "model_accessibility": "API access",
  "notability_criteria": "Training cost",
  "open_weights": false,
  "organization": "OpenAI",
  "organization_categorization": "Industry",
  "parameters": null,
  "publication_date": "2025-02-27",
  "reference": "Introducing GPT-4.5",
  "source_url": "https://epoch.ai/data/notable_ai_models.csv",
  "task": "Language modeling/generation,Question answering,Quantitative reasoning,Translation,Visual question answering,Code generation,Instruction interpretation",
  "training_compute_cost_2023_usd": 365973638.1761425,
  "training_compute_flop": 3.8e+26,
  "training_dataset": "Unspecified unreleased",
  "training_dataset_size": null,
  "training_hardware": null,
  "training_power_draw_w": null,
  "training_time_hours": 3000
}
```

### Response fields

| Field | Meaning |
|---|---|
| `model` | Name of the AI model. |
| `organization` | Entity or lab responsible for developing the model. |
| `publication_date` | Release or publication date formatted as YYYY-MM-DD. |
| `training_compute_flop` | Estimated total floating-point operations used during training. |
| `training_compute_cost_2023_usd` | Estimated training compute cost normalized to 2023 US dollars. |
| `training_time_hours` | Estimated total training duration measured in hours. |
| `model_accessibility` | Accessibility classification of the model, such as 'API access' or open-source availability. |
| `open_weights` | Boolean flag indicating whether the model weights are publicly downloadable. |
| `frontier_model` | Boolean flag indicating whether the model meets frontier model thresholds. |

### Notes

- The `name` parameter supports case-insensitive exact matching as well as substrings.
- Fields for undisclosed metrics, such as parameters, dataset size, or specific hardware models, return `null`.
- If you do not know the exact model name, use [epoch/search-models](search-models.md) to query the model catalog first.
- Data comes from Epoch AI and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/epoch/get-model.json`](../../../catalog/models/epoch/get-model.json) · Store page: https://www.sandbase.ai/model/epoch/get-model
