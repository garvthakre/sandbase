# OpenAI developer docs Model Deprecations API: pricing, parameters and code examples

`developers-openai/model-deprecations` · data API · OpenAI developer docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openai-developer-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=developers-openai%2Fmodel-deprecations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To check whether an OpenAI model or endpoint is deprecated, when it shuts down and what replaces it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=developers-openai%2Fmodel-deprecations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=developers-openai%2Fmodel-deprecations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "developers-openai/model-deprecations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('developers-openai/model-deprecations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("developers-openai/model-deprecations", {});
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
	result, err := c.Run(ctx, "developers-openai/model-deprecations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/developers-openai/model-deprecations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum rows (default 100).  |
| `status` | string |  | Default all.  |
| `model_param` | string |  | Model ID or name fragment, e.g. gpt-4o-mini or whisper-1.  |

## Details

This API returns historical and upcoming model and endpoint deprecations published in OpenAI developer documentation, sorted with the newest announcements first. Each entry provides shutdown dates, deprecated model IDs, and suggested replacement models. Queries accept optional filters for model identifier substrings, deprecation status, and row limits.

### Use cases

- Audit active model configurations across services to detect upcoming shutdowns before outages occur.
- Identify recommended replacement model IDs when planning API migration roadmaps.
- Automate Slack or email alerts when an in-use model is added to deprecation notices.
- Review historical shutdown dates to debug failures in legacy codebases using retired endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/developers-openai/model-deprecations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum rows (default 100). |
| `model_param` | string | No | Model ID or name fragment, e.g. gpt-4o-mini or whisper-1. |
| `status` | string | No | Default all. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "deprecations": [
    {
      "anchor": "upcoming-deprecations",
      "announced_on": "2026-12-01",
      "group": null,
      "model": "<a id=\"2026-12-01-gpt-realtime-2\"></a>gpt-realtime-2",
      "model_ids": [
        "gpt-realtime-2"
      ],
      "notice": "Upcoming deprecations",
      "price": null,
      "replacement": "gpt-realtime-2.1",
      "replacement_ids": [
        "gpt-realtime-2.1"
      ],
      "shutdown_date": "2027-06-01",
      "shutdown_date_raw": "Jun 1, 2027",
      "status": "upcoming",
      "url": "https://developers.openai.com/api/docs/deprecations#upcoming-deprecations"
    }
  ],
  "matched": 158,
  "observed_at_ms": 1798475012531,
  "source_url": "https://developers.openai.com/api/docs/deprecations",
  "total_rows": 158
}
```

### Response fields

| Field | Meaning |
|---|---|
| `deprecations[].announced_on` | The date the deprecation was announced, formatted as YYYY-MM-DD. |
| `deprecations[].model_ids[]` | Specific model identifiers or parameter tags affected by the deprecation notice. |
| `deprecations[].shutdown_date` | The scheduled or completed shutdown date, formatted as YYYY-MM-DD. |
| `deprecations[].shutdown_date_raw` | The shutdown date string as originally formatted in the documentation source. |
| `deprecations[].status` | Current lifecycle status of the deprecation, such as upcoming. |
| `deprecations[].replacement` | Text description of the recommended alternative model, tier, or migration guidance. |
| `deprecations[].replacement_ids[]` | Suggested model identifiers or configuration options to use instead of the deprecated items. |
| `matched` | Total count of deprecation entries matching the request filters. |

### Notes

- The `model_param` parameter accepts exact model IDs or partial substrings (e.g., whisper-1 or gpt-4o-mini).
- The `limit` parameter caps the number of returned deprecations and defaults to 100.
- The `status` parameter defaults to "all" but can filter for specific lifecycle states.
- To inspect currently available models rather than deprecation schedules, use [developers-openai/list-models](list-models.md).
- Data comes from OpenAI developer docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/developers-openai/model-deprecations.json`](../../../catalog/models/developers-openai/model-deprecations.json) · Store page: https://www.sandbase.ai/model/developers-openai/model-deprecations
