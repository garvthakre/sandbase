# OpenAI developer docs Changelog API: pricing, parameters and code examples

`developers-openai/changelog` · data API · OpenAI developer docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openai-developer-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=developers-openai%2Fchangelog#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To see what changed in the OpenAI API recently, or when a model or feature was released.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=developers-openai%2Fchangelog#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=developers-openai%2Fchangelog#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "developers-openai/changelog"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('developers-openai/changelog', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("developers-openai/changelog", {});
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
	result, err := c.Run(ctx, "developers-openai/changelog", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/developers-openai/changelog` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum entries (default 20).  |
| `since` | string |  | Only entries on or after this date (YYYY-MM-DD). Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `until` | string |  | Only entries on or before this date. Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `model_param` | string |  | Only entries tagged with this model ID, e.g. gpt-6.1-sol.  |

## Details

This API returns dated changelog entries from the OpenAI developer documentation, ordered from newest to oldest. Each record includes the release date, change category, tagged models, affected API routes, and full Markdown content. Requests accept optional filters for date boundaries, specific model tags, and response limits.

### Use cases

- Track when specific OpenAI models or API features were officially introduced or altered.
- Monitor updates, additions, and fixes made to specific endpoints such as responses or webhooks.
- Audit historical API changes over a specific date range for system maintenance and upgrades.
- Feed an internal developer alert system whenever new OpenAI features or API announcements are posted.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/developers-openai/changelog" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum entries (default 20). |
| `model_param` | string | No | Only entries tagged with this model ID, e.g. gpt-6.1-sol. |
| `since` | string | No | Only entries on or after this date (YYYY-MM-DD). Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `until` | string | No | Only entries on or before this date. Pattern: ^\d{4}-\d{2}-\d{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "entries": [
    {
      "apis": [
        "v1/responses"
      ],
      "content": "Organizations approved for [GPT-6.2 Cyber](https://developers.openai.com/api/docs/models/gpt-6.2-cyber) can use the Responses API to investigate vulnerabilit...",
      "date": "2026-12-21",
      "kind": "Feature",
      "models": [
        "gpt-6.2-cyber"
      ]
    }
  ],
  "latest_date": "2026-12-21",
  "matched": 218,
  "observed_at_ms": 1798475008034,
  "source_url": "https://developers.openai.com/api/docs/changelog"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of changelog entries returned in this response. |
| `matched` | Total count of entries matching the specified filter criteria. |
| `latest_date` | The date of the most recent changelog entry available, formatted as YYYY-MM-DD. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the data was captured. |
| `entries[].date` | Publication date of the entry in YYYY-MM-DD format. |
| `entries[].kind` | Type of update, such as Feature, change, Fix, or Announcement. |
| `entries[].apis[]` | API route paths associated with the changelog entry. |
| `entries[].models[]` | Model IDs tagged in the changelog entry, or an empty list if none are specified. |
| `entries[].content` | Markdown text describing the update and linking to relevant documentation. |

### Notes

- Date parameters 'since' and 'until' require the YYYY-MM-DD string format.
- The 'limit' parameter defaults to 20 if omitted.
- To look up model retirement dates instead of release changelogs, use [developers-openai/model-deprecations](model-deprecations.md).
- Data comes from OpenAI developer docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/developers-openai/changelog.json`](../../../catalog/models/developers-openai/changelog.json) · Store page: https://www.sandbase.ai/model/developers-openai/changelog
