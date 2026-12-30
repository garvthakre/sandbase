# Composio Tool & Integration Directory Search Toolkits API: pricing, parameters and code examples

`composio/search-toolkits` · data API · Composio Tool & Integration Directory · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/composio-tool-integration-directory.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=composio%2Fsearch-toolkits#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding available Composio app toolkits (such as github, slack, gmail, notion, hubspot) and their canonical documentation URLs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=composio%2Fsearch-toolkits#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=composio%2Fsearch-toolkits#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "composio/search-toolkits", "query": "github"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('composio/search-toolkits', {'query': 'github'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("composio/search-toolkits", {
  "query": "github"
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
	result, err := c.Run(ctx, "composio/search-toolkits", sandbase.Params{
		"query": "github",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/composio/search-toolkits` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based results page (default 1).  |
| `limit` | number |  | Max toolkits per page (default 20, max 50).  |
| `query` | string |  | Optional case-insensitive substring filter on toolkit slug (for example, 'github' or 'google').  |
| `continuation` | string |  | Next-page cursor.  |

## Details

This endpoint searches and lists Composio toolkits and app integrations indexed from the canonical documentation sitemap. It accepts an optional substring query to filter toolkits by slug, along with pagination parameters like page, limit, and continuation tokens. It returns matching toolkit slugs along with their canonical web documentation and raw Markdown URLs.

### Use cases

- Checking whether Composio supports a specific service like GitHub, Slack, or Google Workspace.
- Discovering canonical toolkit slugs to pass into downstream endpoints for detailed tool schemas.
- Retrieving raw Markdown documentation URLs for toolkits to index in LLM context or RAG pipelines.
- Populating an integration directory or app-selection dropdown in a custom user interface.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/composio/search-toolkits" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "github"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Next-page cursor. |
| `limit` | number | No | Max toolkits per page (default 20, max 50). |
| `page` | number | No | 1-based results page (default 1). |
| `query` | string | No | Optional case-insensitive substring filter on toolkit slug (for example, 'github' or 'google'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": null,
  "count": 2,
  "has_more": false,
  "items": [
    {
      "markdown_url": "https://docs.composio.dev/toolkits/github.md",
      "slug": "github",
      "url": "https://docs.composio.dev/toolkits/github"
    }
  ],
  "page": 1,
  "query": "github",
  "total_count": 2
}
```

### Response fields

| Field | Meaning |
|---|---|
| `continuation` | Opaque cursor string for retrieving the next page of results, or null when on the final page. |
| `count` | Integer count of toolkit records returned in the current response page. |
| `has_more` | Boolean indicating whether additional matching toolkits exist beyond the current page. |
| `items[].markdown_url` | Direct HTTPS URL to the raw Markdown documentation file for the toolkit. |
| `items[].slug` | Unique string identifier for the toolkit (for example, 'github'). |
| `items[].url` | Canonical web URL for the toolkit documentation page on docs.composio.dev. |
| `page` | 1-based integer index of the current results page. |
| `query` | Echo of the substring filter applied to toolkit slugs in the request. |
| `total_count` | Total integer count of toolkits matching the query across all available pages. |

### Notes

- The query parameter performs a case-insensitive substring match specifically on the toolkit slug.
- Pagination supports both page-based indexing (default limit of 20, max 50) and cursor-based navigation using the continuation token.
- You can pass the returned slug into [composio/get-toolkit](get-toolkit.md) to fetch detailed actions and configuration parameters for an integration.
- Data comes from Composio Tool & Integration Directory and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/composio/search-toolkits.json`](../../../catalog/models/composio/search-toolkits.json) · Store page: https://www.sandbase.ai/model/composio/search-toolkits
