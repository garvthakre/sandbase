# Instatus Documentation Articles API: pricing, parameters and code examples

`instatus/list-help-docs` · data API · Instatus · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/instatus.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=instatus%2Flist-help-docs#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Discovering Instatus documentation articles on status pages, API endpoints, monitors, webhooks, and integrations.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=instatus%2Flist-help-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=instatus%2Flist-help-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "instatus/list-help-docs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('instatus/list-help-docs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("instatus/list-help-docs", {});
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
	result, err := c.Run(ctx, "instatus/list-help-docs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/instatus/list-help-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum articles to return (default 25, max 100).  |
| `query` | string |  | Optional case-insensitive substring filter matching the doc path or derived title.  |
| `section` | string |  | Optional path section filter (e.g. 'api', 'monitoring', 'status-page').  |

## Details

This API returns a list of help and API reference articles from the Instatus documentation sitemap. It accepts optional filters to narrow results by section or search query, alongside a limit parameter to control response size. Each result includes article metadata such as the title, URL path, category section, and last modified date.

### Use cases

- Discovering API endpoint references and schemas across the Instatus developer documentation.
- Locating setup guides for specific features like monitoring, webhooks, and status pages using section filters.
- Searching documentation by keyword to find troubleshooting articles matching titles or paths.
- Tracking documentation updates by filtering and sorting articles by their last modified date.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/instatus/list-help-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum articles to return (default 25, max 100). |
| `query` | string | No | Optional case-insensitive substring filter matching the doc path or derived title. |
| `section` | string | No | Optional path section filter (e.g. 'api', 'monitoring', 'status-page'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "lastmod": "2026-06-10",
      "path": "/help/api/audience-groups",
      "section": "api",
      "title": "Audience Groups",
      "url": "https://instatus.com/help/api/audience-groups"
    }
  ],
  "total_pages": 121
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of documentation articles matching the request criteria. |
| `items[].lastmod` | Date when the article was last updated, in YYYY-MM-DD format. |
| `items[].path` | Relative URL path for the documentation article. |
| `items[].section` | Documentation category or section the article belongs to, such as 'api'. |
| `items[].title` | Title of the documentation article. |
| `items[].url` | Absolute URL to the live documentation article. |
| `total_pages` | Total number of available pages based on the current limit and filters. |

### Notes

- The `limit` parameter controls how many articles are returned per request, defaulting to 25 with a maximum allowed value of 100.
- The `query` parameter performs a case-insensitive substring match against the article path and derived title.
- You can filter articles by category such as 'api', 'monitoring', or 'status-page' using the `section` parameter.
- Use [instatus/get-help-doc](get-help-doc.md) to fetch the full content of an article discovered via its `path`.
- Data comes from Instatus and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/instatus/list-help-docs.json`](../../../catalog/models/instatus/list-help-docs.json) · Store page: https://www.sandbase.ai/model/instatus/list-help-docs
