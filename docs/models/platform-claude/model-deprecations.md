# Claude Developer Platform docs Model Deprecations API: pricing, parameters and code examples

`platform-claude/model-deprecations` · data API · Claude Developer Platform docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/claude-developer-platform-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=platform-claude%2Fmodel-deprecations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To check whether a model is deprecated or retired, when it retires, what replaces it, or which request parameters are deprecated.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=platform-claude%2Fmodel-deprecations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=platform-claude%2Fmodel-deprecations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "platform-claude/model-deprecations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('platform-claude/model-deprecations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("platform-claude/model-deprecations", {});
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
	result, err := c.Run(ctx, "platform-claude/model-deprecations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/platform-claude/model-deprecations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `model_param` | string |  | Case-insensitive substring filter on the model name or ID, e.g. `haiku`.  |

## Details

This API returns lifecycle statuses, retirement dates, replacement recommendations, and parameter deprecations for Claude models from the official developer platform documentation. It accepts an optional substring filter to narrow down results by model name or identifier.

### Use cases

- Verify whether a specific model ID is currently Active, Deprecated, or Retired.
- Identify recommended replacement models and planned retirement dates before upgrading application dependencies.
- Check which API parameters return errors or have been removed in specific API versions.
- Track minimum support commitments via not-earlier-than retirement dates for long-term planning.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/platform-claude/model-deprecations" \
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
  "announcements": [
    {
      "announced": "2026-11-23",
      "api_id": "claude-opus-4-5-20251101",
      "recommended_replacement": "claude-opus-5-6 or claude-opus-5-5",
      "retirement": "January 22, 2027",
      "retirement_date": "2027-01-22",
      "title": "Claude Opus 4.5 model"
    }
  ],
  "count": 27,
  "markdown_url": "https://platform.claude.com/docs/en/about-claude/model-deprecations.md",
  "models": [
    {
      "announced": null,
      "api_id": "claude-fable-5-2",
      "deprecated": null,
      "deprecated_date": null,
      "recommended_replacement": null,
      "retirement": "Not sooner than November 9, 2027",
      "retirement_date": null,
      "retirement_not_before": "2027-11-09",
      "state": "Active"
    }
  ],
  "observed_at_ms": 1798475149283,
  "parameter_deprecations": [
    {
      "behavior": "Returns a 400 error. Earlier API versions return it when set to a non-default value on Claude 4.7 and later models and Claude Mythos Preview.",
      "parameters": [
        "temperature"
      ],
      "recommended_replacement": "Omit and use prompting to guide model behavior.",
      "status": "Removed in API version 2026-10-21"
    }
  ],
  "url": "https://platform.claude.com/docs/en/about-claude/model-deprecations"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `models[].api_id` | The unique API identifier for the model, such as claude-opus-4-5-20251101. |
| `models[].state` | The current lifecycle state of the model, such as Active, Deprecated, or Retired. |
| `models[].retirement_date` | The confirmed retirement date in YYYY-MM-DD format, or null if not yet scheduled. |
| `models[].retirement_not_before` | The earliest possible retirement date guaranteed for the model in YYYY-MM-DD format. |
| `models[].recommended_replacement` | The recommended substitute model identifier or null if none is specified. |
| `announcements[].announced` | The date when the deprecation or retirement was officially announced in YYYY-MM-DD format. |
| `parameter_deprecations[].parameters` | List of API request parameter names that are deprecated or removed. |
| `parameter_deprecations[].behavior` | Description of the API error or behavior triggered when using the deprecated parameters. |
| `count` | The total number of model entries returned in the models array. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the deprecation data was captured. |

### Notes

- The `model_param` filter applies a case-insensitive substring search across model names and API IDs.
- Sending an empty JSON request body returns all documented models, announcements, and parameter deprecations.
- To inspect full technical details or specifications for an active model, see [platform-claude/get-model](get-model.md) or [platform-claude/list-models](list-models.md).
- Data comes from Claude Developer Platform docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/platform-claude/model-deprecations.json`](../../../catalog/models/platform-claude/model-deprecations.json) · Store page: https://www.sandbase.ai/model/platform-claude/model-deprecations
