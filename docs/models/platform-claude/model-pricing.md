# Claude Developer Platform docs Model Pricing API: pricing, parameters and code examples

`platform-claude/model-pricing` · data API · Claude Developer Platform docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/claude-developer-platform-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=platform-claude%2Fmodel-pricing#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To answer what a Claude model costs per million tokens, including caching and batch discounts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=platform-claude%2Fmodel-pricing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=platform-claude%2Fmodel-pricing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "platform-claude/model-pricing"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('platform-claude/model-pricing', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("platform-claude/model-pricing", {});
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
	result, err := c.Run(ctx, "platform-claude/model-pricing", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/platform-claude/model-pricing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `model_param` | string |  | Case-insensitive substring filter on the model name or ID, e.g. `haiku`.  |

## Details

Returns official token pricing across Claude models, covering base inputs, outputs, prompt caching writes and hits, Batch API processing, and fast mode rates. The endpoint accepts an optional model name filter to retrieve pricing for a specific model family or variant.

### Use cases

- Estimate API expenditure across standard, batch, and prompt-cached inference workloads.
- Compare token rates between standard mode and fast mode for supported models.
- Calculate cost reductions gained from 5-minute and 1-hour prompt cache hits.
- Reference pricing multipliers and tier footnotes programmatically for internal cost modeling.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/platform-claude/model-pricing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `model_param` | string | No | Case-insensitive substring filter on the model name or ID, e.g. `haiku`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 24,
  "fast_mode": [
    {
      "input": {
        "raw": "$16 USD / MTok",
        "usd_per_mtok": 16
      },
      "model": "Claude Fable 5.2",
      "output": {
        "raw": "$80 USD / MTok",
        "usd_per_mtok": 80
      }
    }
  ],
  "footnotes": [
    {
      "marker": "1",
      "text": "Cache hits and refreshes on Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, and Claude Mythos 5.1 are priced at 0.025x the base input price."
    }
  ],
  "markdown_url": "https://platform.claude.com/docs/en/about-claude/pricing.md",
  "models": [
    {
      "base_input": {
        "raw": "$8 / MTok",
        "usd_per_mtok": 8
      },
      "batch_input": {
        "raw": "$4 / MTok",
        "usd_per_mtok": 4
      },
      "batch_output": {
        "raw": "$20 / MTok",
        "usd_per_mtok": 20
      },
      "cache_hit": {
        "raw": "$0.20 / MTok",
        "usd_per_mtok": 0.2
      },
      "cache_write_1h": {
        "raw": "$16 / MTok",
        "usd_per_mtok": 16
      },
      "cache_write_5m": {
        "raw": "$10 / MTok",
        "usd_per_mtok": 10
      },
      "footnotes": [
        "1"
      ],
      "label": "Claude Fable 5.2",
      "model": "Claude Fable 5.2",
      "note": null,
      "output": {
        "raw": "$40 / MTok",
        "usd_per_mtok": 40
      }
    }
  ],
  "observed_at_ms": 1798475151546,
  "unit": "USD per million tokens",
  "url": "https://platform.claude.com/docs/en/about-claude/pricing"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of model pricing entries returned in the response. |
| `models[].model` | Name of the model associated with the rate specifications. |
| `models[].base_input.usd_per_mtok` | Base input cost as a numeric value in USD per million tokens. |
| `models[].output.usd_per_mtok` | Standard output token cost as a numeric value in USD per million tokens. |
| `models[].cache_write_5m.usd_per_mtok` | Cost to write to a 5-minute prompt cache in USD per million tokens. |
| `models[].cache_hit.usd_per_mtok` | Cost applied to read tokens that match an active prompt cache in USD per million tokens. |
| `models[].batch_input.usd_per_mtok` | Discounted input rate when using the asynchronous Batch API in USD per million tokens. |
| `fast_mode[].output.usd_per_mtok` | Output rate for fast mode executions in USD per million tokens. |
| `footnotes[].text` | Explanatory text explaining pricing conditions, exclusions, or multiplier rules. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds recording when the pricing data was captured. |

### Notes

- The optional `model_param` accepts a case-insensitive substring filter to match against model names or IDs.
- Submitting an empty request body returns pricing data for all active and legacy models listed on the documentation page.
- To verify technical identifiers and context windows alongside cost figures, cross-reference with [platform-claude/list-models](list-models.md) or [platform-claude/get-model](get-model.md).
- Data comes from Claude Developer Platform docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/platform-claude/model-pricing.json`](../../../catalog/models/platform-claude/model-pricing.json) · Store page: https://www.sandbase.ai/model/platform-claude/model-pricing
