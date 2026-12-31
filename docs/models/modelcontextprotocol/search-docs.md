# Model Context Protocol Docs Topic Search API: pricing, parameters and code examples

`modelcontextprotocol/search-docs` · data API · Model Context Protocol Docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/model-context-protocol-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=modelcontextprotocol%2Fsearch-docs#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding relevant MCP specification sections, transport details, OAuth/authorization guides, or SDK docs by natural-language or keyword query.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=modelcontextprotocol%2Fsearch-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=modelcontextprotocol%2Fsearch-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "modelcontextprotocol/search-docs", "query": "transport"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('modelcontextprotocol/search-docs', {'query': 'transport'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("modelcontextprotocol/search-docs", {
  "query": "transport"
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
	result, err := c.Run(ctx, "modelcontextprotocol/search-docs", sandbase.Params{
		"query": "transport",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/modelcontextprotocol/search-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum search results to return (default 10, max 50).  |
| `query` | string | yes | Search query (e.g. 'transport', 'authorization', 'tools').  |

## Details

This API searches Model Context Protocol (MCP) documentation and specifications. It requires a text query string and accepts an optional result limit. The response returns an array of matched documentation sections with titles, snippets, URLs, and relevance scores.

### Use cases

- Find specification requirements and definitions for standard client-server transports like stdio and SSE.
- Locate documentation and setup guides for MCP authorization, tokens, and OAuth flows.
- Retrieve SDK reference guides and developer tutorials for implementing tools and resources.
- Look up version-specific protocol sections across archived and current specification releases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/modelcontextprotocol/search-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "transport"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum search results to return (default 10, max 50). |
| `query` | string | Yes | Search query (e.g. 'transport', 'authorization', 'tools'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "path": "/specification/2024-11-05/basic/transports",
      "score": 1,
      "snippet": "MCP currently defines two standard transport mechanisms for client-server communication: 1. [stdio](#stdio), communication over standard in and standard out ...",
      "title": "Transports",
      "url": "https://modelcontextprotocol.io/specification/2024-11-05/basic/transports"
    }
  ],
  "query": "transport",
  "returned": 10,
  "url": "https://modelcontextprotocol.io/.well-known/search?q=transport"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of matching documentation pages and specification sections. |
| `items[].path` | Relative path of the document on modelcontextprotocol.io. |
| `items[].score` | Relevance score of the search result, where higher decimal values represent stronger matches. |
| `items[].snippet` | Text excerpt from the document showing the context around the matching query terms. |
| `items[].title` | Title or section heading of the documentation page. |
| `items[].url` | Full canonical URL linking directly to the document or specification page. |
| `query` | The search term submitted with the request. |
| `returned` | Total count of search result items included in the response. |
| `url` | The endpoint URL queried to generate these search results. |

### Notes

- The `limit` parameter accepts an integer between 1 and 50, defaulting to 10 if omitted.
- Matches can span multiple protocol specification versions that share identical section titles.
- To retrieve the full content of a matched path, pass the path or URL to [modelcontextprotocol/get-doc](get-doc.md).
- Data comes from Model Context Protocol Docs and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/modelcontextprotocol/search-docs.json`](../../../catalog/models/modelcontextprotocol/search-docs.json) · Store page: https://www.sandbase.ai/model/modelcontextprotocol/search-docs
