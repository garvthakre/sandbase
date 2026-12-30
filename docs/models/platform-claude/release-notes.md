# Claude Developer Platform docs Release Notes API: pricing, parameters and code examples

`platform-claude/release-notes` · data API · Claude Developer Platform docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/claude-developer-platform-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=platform-claude%2Frelease-notes#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find when an API feature, model or parameter change shipped, or what changed recently.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=platform-claude%2Frelease-notes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=platform-claude%2Frelease-notes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "platform-claude/release-notes"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('platform-claude/release-notes', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("platform-claude/release-notes", {});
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
	result, err := c.Run(ctx, "platform-claude/release-notes", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/platform-claude/release-notes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Case-insensitive text an item must contain, e.g. `budget_tokens`.  |
| `limit` | number |  | Entries per page (default 10).  |
| `since` | string |  | Only entries on or after this date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `offset` | number |  | Matched entries to skip.  |

## Details

This API returns dated release notes for the Claude API, SDKs, and Console in reverse chronological order, with each entry detailing an ISO date and an array of update items in Markdown format. It accepts optional filter parameters for keywords and starting dates, as well as pagination parameters.

### Use cases

- Track when new Claude model versions, parameters, or beta headers are released.
- Search for historical changes and deprecation notices related to specific parameters like budget_tokens.
- Monitor infrastructure and security updates such as TLS certificate updates or credential changes.
- Fetch all platform updates shipped since a specific deployment date to assess breaking changes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/platform-claude/release-notes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Entries per page (default 10). |
| `offset` | number | No | Matched entries to skip. |
| `q` | string | No | Case-insensitive text an item must contain, e.g. `budget_tokens`. |
| `since` | string | No | Only entries on or after this date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "entries": [
    {
      "date": "2026-12-22",
      "date_raw": "December 22, 2026",
      "items": [
        "Claude Enterprise cost and usage reports can now have `null` in `model`, `product`, and `context_window`. This applies to data from November 1, 2026 (UTC), i..."
      ]
    }
  ],
  "markdown_url": "https://platform.claude.com/docs/en/release-notes/overview.md",
  "matched_entries": 188,
  "newest_date": "2026-12-22",
  "next_offset": 10,
  "observed_at_ms": 1798475153886,
  "query": {
    "limit": 10,
    "offset": 0,
    "q": null,
    "since": null
  },
  "total_entries": 188,
  "url": "https://platform.claude.com/docs/en/release-notes/overview"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `entries[]` | List of release note records arranged from newest to oldest. |
| `entries[].date` | Release date formatted as an ISO 8601 date string (YYYY-MM-DD). |
| `entries[].date_raw` | Human-readable release date string as originally published. |
| `entries[].items[]` | Markdown-formatted text string detailing a single release note item. |
| `count` | Number of release note entries returned in the current response page. |
| `matched_entries` | Total count of release note entries matching the provided filters. |
| `next_offset` | Offset number to provide in the next request to fetch the following page of results. |
| `newest_date` | ISO 8601 date of the most recent release note entry found. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the documentation was indexed. |

### Notes

- Filter items using the `since` parameter formatted as `YYYY-MM-DD` and apply case-insensitive text filtering to items using `q`.
- Paginate through results by setting `limit` and `offset`, continuing with the integer provided in `next_offset`.
- For scheduled model retirements rather than general feature releases, see [platform-claude/model-deprecations](model-deprecations.md).
- Data comes from Claude Developer Platform docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/platform-claude/release-notes.json`](../../../catalog/models/platform-claude/release-notes.json) · Store page: https://www.sandbase.ai/model/platform-claude/release-notes
