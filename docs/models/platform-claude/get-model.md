# Claude Developer Platform Docs Model Details API: pricing, parameters and code examples

`platform-claude/get-model` · data API · Claude Developer Platform docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/claude-developer-platform-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=platform-claude%2Fget-model#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For a structured overview of one model (for example Claude Haiku 5.5: pricing, context window, availability, parameter restrictions).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=platform-claude%2Fget-model#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=platform-claude%2Fget-model#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "platform-claude/get-model", "model_param": "claude-fable-5-2"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('platform-claude/get-model', {'model_param': 'claude-fable-5-2'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("platform-claude/get-model", {
  "model_param": "claude-fable-5-2"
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
	result, err := c.Run(ctx, "platform-claude/get-model", sandbase.Params{
		"model_param": "claude-fable-5-2",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/platform-claude/get-model` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a model page URL, e.g. https://platform.claude.com/docs/en/models/haiku-5-5/overview. Pattern: ^https?://.  |
| `max_chars` | number |  | Truncate `content` to this many characters; the whole text is returned when omitted.  |
| `model_param` | string |  | Model name, API ID or slug, e.g. `Claude Haiku 5.5`, `claude-haiku-5-5`, `claude-haiku-4-5-20251001`, `haiku-5-5`.  |

## Details

This endpoint returns the documentation overview for a single Claude model, including token limits, pricing rates, availability timelines, and platform-specific identifiers. Requests require either a model identifier passed via `model_param` or a direct documentation URL passed via `url`.

### Use cases

- Look up context window sizes and maximum output token limits for model integration planning.
- Retrieve deployment model IDs across platforms like Amazon Bedrock and Google Cloud Vertex AI.
- Check parameter compatibility and sampling restrictions listed in the model's caveats.
- Verify current model lifecycle statuses, release dates, and planned retirement schedules.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/platform-claude/get-model" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model_param": "claude-fable-5-2"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Truncate `content` to this many characters; the whole text is returned when omitted. |
| `model_param` | string | No | Model name, API ID or slug, e.g. `Claude Haiku 5.5`, `claude-haiku-5-5`, `claude-haiku-4-5-20251001`, `haiku-5-5`. |
| `url` | string | No | Alternatively a model page URL, e.g. https://platform.claude.com/docs/en/models/haiku-5-5/overview. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_id": "claude-fable-5-2",
  "availability": [
    {
      "feature": "Status",
      "value": "Active (latest)"
    }
  ],
  "capabilities": [
    {
      "feature": "Context window",
      "value": "1M tokens"
    }
  ],
  "chars": 10192,
  "content": "**Latest.** Released November 9, 2026.\n\nFor demanding reasoning and long-horizon agentic work\n\nModel ID: `claude-fable-5-2`\n\nContext window: 1M tokens · Max ...",
  "context_window_tokens": 1000000,
  "default_effort": "high",
  "description": "An overview of Claude Fable 5.2: what it's for, model IDs on every platform, context window, output limits, pricing, availability, and resources for building...",
  "good_to_know": [
    "Adaptive thinking is always on and can’t be turned off. Control thinking depth with the [effort parameter](https://platform.claude.com/docs/en/build-with-cla..."
  ],
  "input_usd_per_mtok": 8,
  "knowledge_cutoff": "Jun 2026",
  "markdown_url": "https://platform.claude.com/docs/en/models/fable-5-2/overview.md",
  "max_output_tokens": 128000,
  "modalities": "Text and images → text",
  "name": "Claude Fable 5.2",
  "observed_at_ms": 1798477980048,
  "outline": [
    {
      "anchor": "overview",
      "level": 2,
      "text": "Overview"
    }
  ],
  "output_usd_per_mtok": 40,
  "platform_ids": [
    {
      "model_id": "claude-fable-5-2",
      "platform": "Claude API"
    }
  ],
  "platforms": [
    "Claude API"
  ],
  "pricing": [
    {
      "feature": "Input",
      "value": "$8 / MTok"
    }
  ],
  "released": "November 9, 2026",
  "released_date": "2026-11-09",
  "retirement": "Not sooner than November 9, 2027",
  "slug": "fable-5-2",
  "status": "Active (latest)",
  "summary": "For demanding reasoning and long-horizon agentic work",
  "tag": "Latest",
  "thinking": "Adaptive (always on)",
  "training_data_cutoff": "Jun 2026",
  "truncated": false,
  "url": "https://platform.claude.com/docs/en/models/fable-5-2/overview"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `api_id` | The standard API model identifier string used in direct API calls. |
| `context_window_tokens` | The maximum supported context window size expressed in total token count. |
| `max_output_tokens` | The maximum number of generation tokens allowed per request. |
| `input_usd_per_mtok` | The standard cost in US dollars per one million input tokens. |
| `output_usd_per_mtok` | The standard cost in US dollars per one million output tokens. |
| `platform_ids[]` | List mapping each supported platform name to its exact deployment model ID. |
| `good_to_know[]` | List of operational notes, known limitations, and parameters that trigger 400 errors. |
| `content` | The raw Markdown content of the model overview page. |
| `truncated` | Boolean indicating whether the markdown content was cut short by the max_chars parameter. |

### Notes

- Specify the target model using either `model_param` (supporting common names, dated API IDs, or slugs) or a full documentation `url`.
- You can restrict the response size by passing `max_chars` to truncate the `content` field.
- If the requested model identifier cannot be resolved, the API returns a `not_found` response.
- To discover available model identifiers before calling this endpoint, query [platform-claude/list-models](list-models.md).
- Data comes from Claude Developer Platform docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/platform-claude/get-model.json`](../../../catalog/models/platform-claude/get-model.json) · Store page: https://www.sandbase.ai/model/platform-claude/get-model
