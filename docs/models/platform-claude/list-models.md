# Claude Developer Platform Docs Model Catalog API: pricing, parameters and code examples

`platform-claude/list-models` · data API · Claude Developer Platform docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/claude-developer-platform-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=platform-claude%2Flist-models#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To compare current Claude models, find a model ID for a platform, or check context window, output limit, effort default and price at a glance.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=platform-claude%2Flist-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=platform-claude%2Flist-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "platform-claude/list-models"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('platform-claude/list-models', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("platform-claude/list-models", {});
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
	result, err := c.Run(ctx, "platform-claude/list-models", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/platform-claude/list-models` with the body above minus `model`.

## Details

Returns the current lineup of Claude models along with their technical specifications, token limits, knowledge cutoffs, platform-specific IDs, and pricing metrics. It requires no request parameters.

### Use cases

- Look up API identifiers across different cloud providers such as Amazon Bedrock, Google Cloud, and Microsoft Foundry.
- Check context window capacities and maximum output token limits to configure client generation parameters.
- Compare default reasoning effort, thinking modes, and relative latency profiles across active model versions.
- Monitor planned model retirement commitments and training cutoff dates for lifecycle planning.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/platform-claude/list-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 4,
  "legacy_models": [],
  "markdown_url": "https://platform.claude.com/docs/en/models/overview.md",
  "models": [
    {
      "alias": "claude-fable-5-2",
      "api_id": "claude-fable-5-2",
      "context_window": "1M tokens",
      "context_window_tokens": 1000000,
      "default_effort": "high",
      "description": "For demanding reasoning and long-horizon agentic work",
      "knowledge_cutoff": "Jun 2026",
      "latency": "Moderate",
      "max_output": "128K tokens",
      "max_output_tokens": 128000,
      "name": "Claude Fable 5.2",
      "other": [],
      "page_url": "https://platform.claude.com/docs/en/models/fable-5-2/overview",
      "platform_ids": [
        {
          "model_id": "global.anthropic.claude-fable-5-2",
          "platform": "Amazon Bedrock"
        }
      ],
      "pricing": {
        "input_usd_per_mtok": 8,
        "output_usd_per_mtok": 40,
        "raw": "$8 / input MTok, $40 / output MTok",
        "starting_price": false
      },
      "retirement": "Not sooner than November 9, 2027",
      "slug": "fable-5-2",
      "thinking": "Adaptive (always on)",
      "training_data_cutoff": "Jun 2026"
    }
  ],
  "notes": [
    {
      "feature": "Comparative latency",
      "note": "Relative to the current lineup. Actual latency depends on prompt length, output length, and thinking effort."
    }
  ],
  "observed_at_ms": 1798475147481,
  "url": "https://platform.claude.com/docs/en/models/overview"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of active models listed in the response. |
| `models[].api_id` | The standard API identifier used when making requests to the model. |
| `models[].context_window_tokens` | The maximum supported context window size expressed as an integer count of tokens. |
| `models[].max_output_tokens` | The maximum generation limit for a single response expressed as an integer count of tokens. |
| `models[].platform_ids[].platform` | The cloud provider or deployment environment hosting the model, such as Amazon Bedrock or Microsoft Foundry. |
| `models[].platform_ids[].model_id` | The provider-specific model string required when calling the model on that platform. |
| `models[].pricing.input_usd_per_mtok` | The standard input cost in US dollars per million tokens. |
| `models[].pricing.output_usd_per_mtok` | The standard output cost in US dollars per million tokens. |
| `models[].retirement` | The earliest guaranteed date before which the model will not be deprecated. |
| `notes[].note` | Explanatory footnote text covering topics such as comparative latency, caching discounts, or ID snapshot behavior. |

### Notes

- The request takes an empty JSON object `{}` and does not accept query or path parameters.
- The `legacy_models` array will be empty when no deprecated or legacy models are currently indexed in the overview.
- For dedicated pricing breakdowns or historical sunset schedules, see [platform-claude/model-pricing](model-pricing.md) and [platform-claude/model-deprecations](model-deprecations.md).
- Data comes from Claude Developer Platform docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/platform-claude/list-models.json`](../../../catalog/models/platform-claude/list-models.json) · Store page: https://www.sandbase.ai/model/platform-claude/list-models
