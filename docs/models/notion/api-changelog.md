# Notion Docs, Help Center, Api Changelog API: pricing, parameters and code examples

`notion/api-changelog` · data API · Notion Docs, Help Center, · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/notion-docs-help-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=notion%2Fapi-changelog#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To check when a Notion API, SDK or Notion MCP change shipped, or what changed since a date.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=notion%2Fapi-changelog#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=notion%2Fapi-changelog#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "notion/api-changelog"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('notion/api-changelog', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("notion/api-changelog", {});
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
	result, err := c.Run(ctx, "notion/api-changelog", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/notion/api-changelog` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Case-insensitive text matched against title and Markdown.  |
| `limit` | number |  | Page size, 1-50. Defaults to 10.  |
| `since` | string |  | Only entries dated on or after this day. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `until` | string |  | Only entries dated on or before this day. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `offset` | number |  | Records to skip. Defaults to 0.  |

## Details

This API retrieves parsed entries from the official Notion developer changelog, sorted in reverse chronological order. It supports filtering by keyword and date ranges, with page-based pagination controls.

### Use cases

- Monitor updates and breaking changes shipped to the Notion API, official SDKs, or Notion MCP tools.
- Retrieve all developer changelog entries released after a specific deployment date.
- Search the changelog history for references to specific parameters, tools, or error names.
- Display an in-app feed of recent Notion platform enhancements and fixes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/notion/api-changelog" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Page size, 1-50. Defaults to 10. |
| `offset` | number | No | Records to skip. Defaults to 0. |
| `q` | string | No | Case-insensitive text matched against title and Markdown. |
| `since` | string | No | Only entries dated on or after this day. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `until` | string | No | Only entries dated on or before this day. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "entries": [
    {
      "date": "2026-12-15",
      "date_label": "December 15, 2026",
      "markdown": "When a page markdown write adds a date mention Notion can't store, such as `<date start=\"2026-02-30\" />` or a time with an unknown time zone, Notion now save...",
      "title": "Dates Notion can't store are saved as text in page markdown writes",
      "url": "https://developers.notion.com/page/changelog#december-15-2026"
    }
  ],
  "latest_date": "2026-12-15",
  "next_offset": 10,
  "observed_at_ms": 1798475104541,
  "query": {
    "limit": 10,
    "offset": 0,
    "q": null,
    "since": null,
    "until": null
  },
  "source_url": "https://developers.notion.com/page/changelog.md",
  "total_count": 177
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of changelog entries returned in the current response page. |
| `total_count` | The total number of changelog entries matching the query parameters across all pages. |
| `next_offset` | The offset value to pass in subsequent requests to retrieve the next page of results, or null if no further records remain. |
| `latest_date` | The ISO 8601 date string (YYYY-MM-DD) of the most recent changelog entry available. |
| `entries[].date` | The ISO 8601 release date (YYYY-MM-DD) of the entry, or null for historical monthly roll-up summaries. |
| `entries[].date_label` | The date heading as rendered in the published documentation. |
| `entries[].title` | The headline title describing the specific change. |
| `entries[].markdown` | The full text content of the changelog entry formatted as Markdown. |
| `entries[].url` | The direct URL linking to the section anchor on the official developer changelog page. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the changelog was observed. |

### Notes

- Date filters `since` and `until` accept strings matching the inclusive YYYY-MM-DD format.
- Pagination is controlled using `limit` (1 to 50, default 10) and `offset` (default 0).
- To search broader documentation topics beyond the changelog, use [notion/search-docs](search-docs.md).
- Data comes from Notion Docs, Help Center, and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/notion/api-changelog.json`](../../../catalog/models/notion/api-changelog.json) · Store page: https://www.sandbase.ai/model/notion/api-changelog
