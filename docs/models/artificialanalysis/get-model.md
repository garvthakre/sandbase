# Artificial Analysis Model Benchmarks API: pricing, parameters and code examples

`artificialanalysis/get-model` · data API · Artificial Analysis · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/artificial-analysis.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=artificialanalysis%2Fget-model#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When you have a model slug from search_models (or a pasted /models/{slug} URL) and need the full benchmark record.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=artificialanalysis%2Fget-model#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=artificialanalysis%2Fget-model#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "artificialanalysis/get-model", "slug": "claude-fable-5-2"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('artificialanalysis/get-model', {'slug': 'claude-fable-5-2'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("artificialanalysis/get-model", {
  "slug": "claude-fable-5-2"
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
	result, err := c.Run(ctx, "artificialanalysis/get-model", sandbase.Params{
		"slug": "claude-fable-5-2",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/artificialanalysis/get-model` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | Model record id from search_models `results[].id` (a UUID). Selects that reasoning effort of the release named by `slug`; not_found when the release page lists no effort with this id. Pattern: ^[0-9A-Fa-f-]+$.  |
| `slug` | string | yes | Model slug (e.g. `claude-fable-5-2`, `gpt-6-luna-high`) or a pasted https://artificialanalysis.ai/models/{slug} URL. A release slug alone returns the release's default effort; pass `id` for another effort. Pattern:…  |

## Details

Returns detailed benchmark evaluations, performance metrics, and pricing for a specific AI model configuration. Requests require a model slug or URL, and optionally accept a specific record UUID to target a non-default reasoning effort tier.

### Use cases

- Look up standardized evaluation scores across coding, agentic, and domain-specific benchmarks for a model.
- Evaluate first-party hosting metrics such as median output token speed and time to first token.
- Compare token pricing tiers, including blended usage estimates and prompt cache discounts.
- Check input and output modalities, supported context window sizes, and reasoning status.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/artificialanalysis/get-model" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "claude-fable-5-2"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | No | Model record id from search_models `results[].id` (a UUID). Selects that reasoning effort of the release named by `slug`; not_found when the release page lists no effort with this id. Pattern: ^[0-9A-Fa-f-]+$. |
| `slug` | string | Yes | Model slug (e.g. `claude-fable-5-2`, `gpt-6-luna-high`) or a pasted https://artificialanalysis.ai/models/{slug} URL. A release slug alone returns the release's default effort; pass `id` for another effort. Pattern: ^[A-Za-z0-9./:_-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "active_parameters_billions": null,
  "benchmarks": {
    "aime25": null,
    "analyst_agent": null,
    "apex_agents": null,
    "briefcase_elo": 1777.53,
    "critpt": 0.354285714285714,
    "gdp_pdf_all_pass": 0.436,
    "gdpval": 1832.99,
    "gpqa": null,
    "harvey_lab": 0.07222222222222222,
    "hle": 0.742817423540315,
    "ifbench": null,
    "itbench_sre": null,
    "lcr": 0.833333333333333,
    "livecodebench": null,
    "mlcr_overall": 0.438888888888889,
    "mmmu_pro": null,
    "omniscience": 66.76666666666667,
    "omniscience_accuracy": 0.7913333333333333,
    "omniscience_hallucination_rate": 0.5926517571884984,
    "scicode": 0.677083333333333,
    "tau2": null,
    "tau_banking": null,
    "terminal_bench_2_1": null,
    "terminal_bench_4_0": 0.595959595959596,
    "terminal_bench_science": 0.747619047619048,
    "terminalbench_hard": null
  },
  "cache_hit_discount_percent": 0.975,
  "capabilities": {
    "economics": 69.4343666666667,
    "engineering": 68.612174391499,
    "finance_and_accounting": 65.4794477314745,
    "healthcare_and_medical": 65.9034835800194,
    "legal": 65.3992206196236,
    "strategy_and_ops": 70.9553428643511
  },
  "context_window_tokens": 1000000,
  "creator": {
    "country": "us",
    "id": "f0aa413f-e8ae-4fcd-9c48-0e049f4f3128",
    "name": "Anthropic",
    "slug": "anthropic",
    "url": null
  },
  "deprecated": false,
  "deprecated_to": null,
  "effort": {
    "label": "max",
    "level": 60,
    "slug": "max"
  },
  "host_model_count": 2,
  "id": "593f2d23-247b-41c9-a679-cebd225f0a9a",
  "intelligence_index": 61.8857992847575,
  "intelligence_index_cost_per_task_usd": {
    "answer": 4.3679288246272066,
    "cache_read": 10.560993735559228,
    "cache_write": 8.820680932677949,
    "input": 19.38241461217159,
    "non_cache_input": 0.0007399439344201001,
    "output": 13.288312460792849,
    "reasoning": 8.920383636165642,
    "total": 32.67072707296444
  },
  "intelligence_index_evaluations": [
    {
      "cost_per_task_usd": 8.902730229707965,
      "output_tokens_per_task": null,
      "score": null,
      "slug": "aa-briefcase",
      "time_per_task_s": null
    }
  ],
  "intelligence_index_is_estimated": null,
  "intelligence_index_output_tokens_per_task": {
    "answer": 109650.38010216266,
    "output": 333701.9697804732,
    "reasoning": 224051.58967831056
  },
  "intelligence_index_run_cost_usd": {
    "answer": 2800.8123306413804,
    "cache_read": 6634.514424606581,
    "cache_write": 5790.3054960535,
    "input": 12434.265672114609,
    "non_cache_input": 9.445751454524,
    "output": 10876.642078244991,
    "reasoning": 8075.829747603611,
    "total": 23310.9077503596
  },
  "intelligence_index_time_per_task_s": 3076.720294515322,
  "is_open_weights": false,
  "is_reasoning": true,
  "knowledge_cutoff_date": null,
  "license_name": null,
  "license_url": null,
  "modalities": {
    "input": [
      "text"
    ],
    "output": [
      "text"
    ]
  },
  "model_weights_source_url": null,
  "name": "Claude Fable 5.2 (Max, Default Fallback)",
  "observed_at_ms": 1798475616731,
  "open_source_categorization": "proprietary",
  "parameters_billions": null,
  "performance": {
    "by_prompt_type": null,
    "data_source": {
      "provider_name": "Anthropic",
      "type": "firstParty"
    },
    "end_to_end_response_time_s": null,
    "output_speed_tokens_per_s": {
      "median": 108.460288176128,
      "p05": null,
      "p95": null,
      "q25": null,
      "q75": null
    },
    "time_to_first_answer_token_s": {
      "input": null,
      "reasoning": null,
      "total": 234.732125469343
    },
    "time_to_first_token_s": {
      "median": 234.732125469343,
      "p05": null,
      "p95": null,
      "q25": null,
      "q75": null
    }
  },
  "pricing_usd_per_1m_tokens": {
    "blended_3_to_1": 16,
    "blended_7_2_1": 5.74,
    "cache_hit": 0.2,
    "cache_write": null,
    "input": 8,
    "output": 40
  },
  "release": {
    "name": "Claude Fable 5.2",
    "slug": "claude-fable-5-2"
  },
  "release_date": "2026-11-09",
  "requested_slug": "claude-fable-5-2",
  "short_name": "Claude Fable 5.2 (max)",
  "size_class": "large",
  "slug": "claude-fable-5-2",
  "source_url": "https://artificialanalysis.ai/models/claude-fable-5-2",
  "url": "https://artificialanalysis.ai/models/claude-fable-5-2"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique UUID identifying this specific model release and reasoning effort record. |
| `intelligence_index` | Composite intelligence evaluation score calculated by Artificial Analysis. |
| `context_window_tokens` | Maximum number of input context tokens supported by the model. |
| `effort.label` | Label for the reasoning effort tier represented in the record, such as max. |
| `benchmarks` | Key-value map containing numeric scores or ELO ratings across various public benchmarks. |
| `performance.output_speed_tokens_per_s.median` | Median generation rate from the first-party provider measured in tokens per second. |
| `pricing_usd_per_1m_tokens.input` | List price for standard input processing in USD per one million tokens. |
| `intelligence_index_evaluations[].slug` | Identifier for an individual benchmark component contributing to the Intelligence Index. |

### Notes

- The `slug` parameter accepts either an identifier string or a complete model URL path like `https://artificialanalysis.ai/models/{slug}`.
- Model releases with multiple reasoning configurations share a single slug; query [search-models](search-models.md) to retrieve specific effort UUIDs to pass into `id`.
- Latency percentiles and benchmark values appear as `null` when telemetry data or evaluations are unavailable for that effort level.
- Data comes from Artificial Analysis and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/artificialanalysis/get-model.json`](../../../catalog/models/artificialanalysis/get-model.json) · Store page: https://www.sandbase.ai/model/artificialanalysis/get-model
