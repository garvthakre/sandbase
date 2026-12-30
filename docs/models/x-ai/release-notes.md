# xAI Release Notes API: pricing, parameters and code examples

`x-ai/release-notes` · data API · xAI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/xai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=x-ai%2Frelease-notes#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find when a Grok model, API feature, price or deprecation shipped, or what changed recently.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=x-ai%2Frelease-notes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=x-ai%2Frelease-notes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "x-ai/release-notes"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('x-ai/release-notes', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("x-ai/release-notes", {});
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
	result, err := c.Run(ctx, "x-ai/release-notes", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/x-ai/release-notes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Case-insensitive text the title or content must contain.  |
| `limit` | number |  | Entries per page (default 10).  |
| `since` | string |  | Only entries from this month on, e.g. `2026-01`. Pattern: ^[0-9]{4}-[0-9]{2}$.  |
| `offset` | number |  | Matched entries to skip.  |

## Details

Returns changelog announcements and release notes for the Grok API, sorted from newest to oldest. Each entry includes the announcement month, title, and Markdown content. Filtering is supported by starting month and text query, with pagination controlled via offset and limit.

### Use cases

- Identify when a specific Grok model version or capability was released or deprecated.
- Search for historical updates regarding rate limits, error codes, and API behavior changes.
- Track monthly product updates and platform feature announcements programmatically.
- Audit model deprecation schedules to plan upcoming software migrations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/x-ai/release-notes" \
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
| `q` | string | No | Case-insensitive text the title or content must contain. |
| `since` | string | No | Only entries from this month on, e.g. `2026-01`. Pattern: ^[0-9]{4}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "entries": [
    {
      "content": "Sudden sharp increases in usage on a model can return a `429` with code `slow_down`. See [Rate limits](/developers/rate-limits#ramp-limits).",
      "month": 12,
      "month_label": "December",
      "period": "2026-12",
      "title": "Ramp limits",
      "year": 2026
    }
  ],
  "markdown_url": "https://docs.grok.com/developers/release-notes.md",
  "matched_entries": 61,
  "next_offset": 10,
  "observed_at_ms": 1798475072206,
  "query": {
    "limit": 10,
    "offset": 0,
    "q": null,
    "since": null
  },
  "total_entries": 61,
  "url": "https://docs.grok.com/developers/release-notes"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of release note entries returned in the current page. |
| `entries[].content` | The Markdown body text describing the release note or platform update. |
| `entries[].month` | The numeric month (1 to 12) associated with the release note. |
| `entries[].period` | The release period formatted as YYYY-MM. |
| `entries[].title` | The headline of the announcement entry. |
| `matched_entries` | The total number of entries that match the query and since filters. |
| `next_offset` | The offset value to provide in the next request to fetch the subsequent page of entries, or null if no more exist. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the data was retrieved. |
| `total_entries` | The total count of all release notes recorded across the entire documentation page. |

### Notes

- Pagination is handled using `limit` and `offset`, and the next page can be fetched using the value provided in `next_offset`.
- The `since` filter requires the `YYYY-MM` format to match releases published in or after that month.
- To search the broader developer documentation beyond release notes, use [x-ai/search-docs](search-docs.md) or check available models via [x-ai/list-models](list-models.md).
- Data comes from xAI and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/x-ai/release-notes.json`](../../../catalog/models/x-ai/release-notes.json) · Store page: https://www.sandbase.ai/model/x-ai/release-notes
