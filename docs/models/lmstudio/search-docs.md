# LM Studio Documentation Search API: pricing, parameters and code examples

`lmstudio/search-docs` · data API · LM Studio · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lm-studio.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lmstudio%2Fsearch-docs#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding LM Studio docs pages for local model serving, OpenAI-compatible APIs, SDKs, integrations, and CLI usage.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lmstudio%2Fsearch-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lmstudio%2Fsearch-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lmstudio/search-docs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lmstudio/search-docs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lmstudio/search-docs", {});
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
	result, err := c.Run(ctx, "lmstudio/search-docs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lmstudio/search-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of documentation pages to return (default 20, max 100).  |
| `query` | string |  | Optional keyword filter over doc paths (e.g. 'server', 'load', 'chat', 'openai', 'mcp').  |
| `section` | string |  | Optional top-level section filter (e.g. 'cli', 'developer', 'python', 'typescript', 'app', 'integrations').  |

## Details

This API searches LM Studio's official documentation sitemap and returns matching page metadata and URLs. It accepts optional filters for text search queries, specific documentation sections, and result limits.

### Use cases

- Locate documentation pages for configuring OpenAI-compatible local API endpoints.
- Find setup guides and code samples for the Python and TypeScript SDKs.
- Search for specific LM Studio CLI commands and usage instructions.
- Discover documentation on connecting external integrations and MCP servers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lmstudio/search-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of documentation pages to return (default 20, max 100). |
| `query` | string | No | Optional keyword filter over doc paths (e.g. 'server', 'load', 'chat', 'openai', 'mcp'). |
| `section` | string | No | Optional top-level section filter (e.g. 'cli', 'developer', 'python', 'typescript', 'app', 'integrations'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "markdown_url": "https://lmstudio.ai/docs/app.md",
      "path": "app",
      "section": "app",
      "title": "app",
      "url": "https://lmstudio.ai/docs/app"
    }
  ],
  "query": null,
  "section": null,
  "source_url": "https://lmstudio.ai/docs/sitemap.xml",
  "total_matches": 176
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items` | List of documentation page entries matching the request filters. |
| `items[].markdown_url` | Direct URL to the raw Markdown version of the documentation page. |
| `items[].path` | Relative documentation path identifying the page hierarchy. |
| `items[].section` | Top-level documentation section, such as 'app', 'cli', 'developer', 'python', 'typescript', or 'integrations'. |
| `items[].title` | Title of the documentation page. |
| `items[].url` | Web URL to the rendered documentation page on the LM Studio website. |
| `query` | Keyword string used to filter page paths, or null if no query was specified. |
| `section` | Section name used to filter results, or null if unconstrained. |
| `source_url` | URL of the source sitemap used to discover documentation pages. |
| `total_matches` | Total count of documentation pages matching the criteria. |

### Notes

- The 'limit' parameter defaults to 20 and has a maximum value of 100 results per request.
- Supported 'section' values include 'cli', 'developer', 'python', 'typescript', 'app', and 'integrations'.
- Use the returned 'markdown_url' or page path with [lmstudio/get-doc](get-doc.md) to retrieve the complete text content of a guide.
- For dedicated command-line walkthroughs without querying the broader sitemap, refer to [lmstudio/list-cli-guides](list-cli-guides.md).
- Data comes from LM Studio and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lmstudio/search-docs.json`](../../../catalog/models/lmstudio/search-docs.json) · Store page: https://www.sandbase.ai/model/lmstudio/search-docs
