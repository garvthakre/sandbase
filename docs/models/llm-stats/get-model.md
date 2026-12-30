# LLM Stats AI Model Leaderboard & Pricing Get Model API: pricing, parameters and code examples

`llm-stats/get-model` · data API · LLM Stats AI Model Leaderboard & Pricing · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/llm-stats-ai-model-leaderboard-pricing.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=llm-stats%2Fget-model#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading a specific AI model's official summary, organization, release date, and details by model_id or URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=llm-stats%2Fget-model#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=llm-stats%2Fget-model#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "llm-stats/get-model", "model_id": "deepseek-v4.1-flash-1214"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('llm-stats/get-model', {'model_id': 'deepseek-v4.1-flash-1214'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("llm-stats/get-model", {
  "model_id": "deepseek-v4.1-flash-1214"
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
	result, err := c.Run(ctx, "llm-stats/get-model", sandbase.Params{
		"model_id": "deepseek-v4.1-flash-1214",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/llm-stats/get-model` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `model_id` | string | yes | Model slug (e.g. deepseek-v4.1-flash-1214) or full llm-stats.com/models/<slug> URL.  |

## Details

This API retrieves metadata for a specific artificial intelligence model, including its developer, release date, description, and reference link. It requires a single parameter containing either the model slug or its full profile URL.

### Use cases

- Displaying release dates and developer information inside an internal model registry.
- Enriching model identifiers collected from benchmarks with full descriptive text.
- Verifying official model names and organization attributions for reporting.
- Fetching direct links to model profile pages to display in comparison tools.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/llm-stats/get-model" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model_id": "deepseek-v4.1-flash-1214"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `model_id` | string | Yes | Model slug (e.g. deepseek-v4.1-flash-1214) or full llm-stats.com/models/<slug> URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "application_category": "Artificial Intelligence",
  "date_published": "2026-12-14",
  "description": "DeepSeek-V4.1-Flash-1214 is the December 14, 2026 update to DeepSeek-V4.1-Flash, building on DeepSeek-V4.1-Flash-1017, with the same architecture and API mod...",
  "model_id": "deepseek-v4.1-flash-1214",
  "name": "DeepSeek-V4.1-Flash-1214",
  "organization": "DeepSeek",
  "url": "https://llm-stats.com/models/deepseek-v4.1-flash-1214"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `model_id` | The unique slug identifier for the model. |
| `name` | The official display name of the model. |
| `organization` | The company, lab, or entity that developed the model. |
| `date_published` | The publication or update date of the model in ISO 8601 YYYY-MM-DD format. |
| `description` | A text summary describing the model, its release context, and its architecture. |
| `application_category` | The high-level domain or classification category assigned to the model. |
| `url` | The canonical URL to the model's detail page on llm-stats.com. |

### Notes

- The `model_id` input accepts either a plain slug (such as `deepseek-v4.1-flash-1214`) or a complete URL path.
- To view aggregate model rankings and evaluation metrics, use [llm-stats/list-leaderboard](list-leaderboard.md).
- To view token costs and plan rates across models, query [llm-stats/list-pricing](list-pricing.md).
- Data comes from LLM Stats AI Model Leaderboard & Pricing and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/llm-stats/get-model.json`](../../../catalog/models/llm-stats/get-model.json) · Store page: https://www.sandbase.ai/model/llm-stats/get-model
