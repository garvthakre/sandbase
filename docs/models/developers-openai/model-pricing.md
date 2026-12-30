# OpenAI developer docs Model Pricing API: pricing, parameters and code examples

`developers-openai/model-pricing` · data API · OpenAI developer docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openai-developer-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=developers-openai%2Fmodel-pricing#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To compare OpenAI model prices or get the official per-token price of a model in a given processing tier.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=developers-openai%2Fmodel-pricing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=developers-openai%2Fmodel-pricing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "developers-openai/model-pricing"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('developers-openai/model-pricing', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("developers-openai/model-pricing", {});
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
	result, err := c.Run(ctx, "developers-openai/model-pricing", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/developers-openai/model-pricing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tier` | string |  | Processing tier.  |
| `limit` | number |  | Maximum rows (default 100).  |
| `category` | string |  | Substring of the pricing section (tab label), e.g. Images, Fine-tuning, Specialized.  |
| `model_param` | string |  | Exact model ID (case-insensitive), e.g. gpt-6-astra.  |

## Details

Returns structured pricing data for OpenAI models across different processing tiers and capability categories. Accepts optional filters for exact model IDs, tiers, section categories, and result limits. Values include both normalized numeric rates in USD per 1M tokens and the raw table cell entries.

### Use cases

- Calculate projected inference costs for different models and context window sizes.
- Compare cost differences across processing tiers such as Standard, Batch, and Flex for a given model.
- Evaluate prompt caching economics by comparing standard input rates against cached input and cache write rates.
- Retrieve fine-tuning and specialized model pricing for budget forecasting.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/developers-openai/model-pricing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Substring of the pricing section (tab label), e.g. Images, Fine-tuning, Specialized. |
| `limit` | number | No | Maximum rows (default 100). |
| `model_param` | string | No | Exact model ID (case-insensitive), e.g. gpt-6-astra. |
| `tier` | string | No | Processing tier. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "matched": 212,
  "observed_at_ms": 1798475015028,
  "rows": [
    {
      "cache_writes": 10,
      "cached_input": 0.4,
      "category": "Flagship models",
      "cells": [
        {
          "column": "Short context input",
          "value": "$8.00"
        }
      ],
      "input": 8,
      "long_context_cache_writes": 20,
      "long_context_cached_input": 0.8,
      "long_context_input": 16,
      "long_context_output": 60,
      "modality": null,
      "model": "gpt-6.3-astra",
      "note": null,
      "output": 40,
      "tier": "Standard",
      "training": null
    }
  ],
  "source_url": "https://developers.openai.com/api/docs/pricing",
  "total_rows": 212,
  "unit": "USD per 1M tokens unless a cell states another unit"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of pricing rows returned in the current response. |
| `matched` | Total number of pricing rows matching the supplied query filters. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the pricing snapshot was recorded. |
| `rows[].model` | Model identifier associated with the pricing row. |
| `rows[].category` | Documentation section or category name, such as Flagship models or Fine-tuning. |
| `rows[].tier` | Processing tier applied to this rate, such as Standard, Batch, or Flex. |
| `rows[].input` | Base cost in USD per 1M short-context input tokens, or null if not applicable. |
| `rows[].output` | Base cost in USD per 1M short-context output tokens, or null if not applicable. |
| `rows[].cells[].value` | Raw text value extracted directly from the documentation pricing table cell. |
| `unit` | Standard measurement unit applied across numeric pricing fields. |

### Notes

- Numeric rate fields represent USD per 1M tokens unless specified otherwise in specialized modality cells.
- The model_param parameter requires an exact, case-insensitive model ID, whereas category matches substrings against section names.
- Responses return a maximum of 100 rows by default unless overridden by the limit parameter.
- You can verify active model availability and lifecycle dates by cross-referencing model IDs with [developers-openai/list-models](list-models.md) and [developers-openai/model-deprecations](model-deprecations.md).
- Data comes from OpenAI developer docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/developers-openai/model-pricing.json`](../../../catalog/models/developers-openai/model-pricing.json) · Store page: https://www.sandbase.ai/model/developers-openai/model-pricing
