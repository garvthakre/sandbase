# Composio Tool & Integration Directory Search Docs API: pricing, parameters and code examples

`composio/search-docs` · data API · Composio Tool & Integration Directory · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/composio-tool-integration-directory.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=composio%2Fsearch-docs#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding Composio SDK quickstarts, session guides, authentication docs, and MCP setup pages.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=composio%2Fsearch-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=composio%2Fsearch-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "composio/search-docs", "query": "quickstart"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('composio/search-docs', {'query': 'quickstart'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("composio/search-docs", {
  "query": "quickstart"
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
	result, err := c.Run(ctx, "composio/search-docs", sandbase.Params{
		"query": "quickstart",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/composio/search-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1).  |
| `limit` | number |  | Max results per page (default 20).  |
| `query` | string | yes | Search keyword.  |
| `section` | string |  | Optional section filter.  |
| `continuation` | string |  | Next-page cursor.  |

## Details

This API searches Composio developer documentation by keyword and optional section filters. It returns matched documentation articles containing page titles, summaries, direct Markdown URLs, and web links. Requests accept a search query along with standard pagination parameters such as page number, item limit, and continuation tokens.

### Use cases

- Find SDK quickstart guides for Python or TypeScript setups.
- Look up authentication and session handling guides for agent workflows.
- Find documentation and configuration steps for Model Context Protocol (MCP) servers.
- Retrieve raw Markdown URLs to ingest documentation into LLM retrieval systems.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/composio/search-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "quickstart"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Next-page cursor. |
| `limit` | number | No | Max results per page (default 20). |
| `page` | number | No | 1-based page number (default 1). |
| `query` | string | Yes | Search keyword. |
| `section` | string | No | Optional section filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": null,
  "count": 1,
  "has_more": false,
  "items": [
    {
      "description": "Install Python or TypeScript packages, create a session, and run an agent.",
      "markdown_url": "https://docs.composio.dev/docs/quickstart.md",
      "path": "/docs/quickstart",
      "section": "Choose your path",
      "title": "SDK quickstart",
      "url": "https://docs.composio.dev/docs/quickstart"
    }
  ],
  "page": 1,
  "query": "quickstart",
  "section": null,
  "total_count": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of documentation results returned in the current response page. |
| `has_more` | Boolean indicator showing whether more result pages are available. |
| `items[].title` | The title of the documentation page. |
| `items[].description` | A brief summary describing the topic and contents of the page. |
| `items[].path` | The relative site path for the document. |
| `items[].section` | The navigation category or section name the page belongs to. |
| `items[].url` | The full HTTPS URL for viewing the document in a web browser. |
| `items[].markdown_url` | The direct HTTPS URL to the raw Markdown source file for the page. |
| `total_count` | The total number of documentation items matching the search query across all pages. |

### Notes

- Pagination is supported through 1-based `page` and `limit` parameters (default limit is 20), or via the `continuation` cursor.
- You can narrow down search results by passing a specific documentation category to the `section` parameter.
- To retrieve the full text or metadata of a specific document, use [composio/get-doc](get-doc.md).
- Data comes from Composio Tool & Integration Directory and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/composio/search-docs.json`](../../../catalog/models/composio/search-docs.json) · Store page: https://www.sandbase.ai/model/composio/search-docs
