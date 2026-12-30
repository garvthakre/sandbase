# Glama MCP Server Registry Get Server API: pricing, parameters and code examples

`glama/get-server` · data API · Glama MCP Server Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/glama-mcp-server-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=glama%2Fget-server#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Get metadata for an MCP server on Glama using its slug or URL. Returns the server name, description, repository link, categories, and exposed tools.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=glama%2Fget-server#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=glama%2Fget-server#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "glama/get-server", "server": "0xzapata/firecrawl-mcp-server"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('glama/get-server', {'server': '0xzapata/firecrawl-mcp-server'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("glama/get-server", {
  "server": "0xzapata/firecrawl-mcp-server"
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
	result, err := c.Run(ctx, "glama/get-server", sandbase.Params{
		"server": "0xzapata/firecrawl-mcp-server",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/glama/get-server` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `server` | string | yes | Server identifier as 'namespace/slug' (e.g. '0xzapata/firecrawl-mcp-server') or full glama.ai/mcp/servers/... URL.  |

## Details

Retrieves comprehensive metadata for a specific Model Context Protocol (MCP) server registered on Glama. It requires a single identifier parameter provided as a namespace and slug combination or a full Glama server URL. The response includes the server name, description, repository link, assigned categories, and exposed tool names.

### Use cases

- Displaying server details, repository links, and descriptions in an MCP integration catalog.
- Checking which tools an MCP server exposes prior to installing or configuring it.
- Resolving Glama server URLs into structured metadata and repository links.
- Validating category tags assigned to a specific MCP server for directory classification.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/glama/get-server" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"server": "0xzapata/firecrawl-mcp-server"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `server` | string | Yes | Server identifier as 'namespace/slug' (e.g. '0xzapata/firecrawl-mcp-server') or full glama.ai/mcp/servers/... URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    "Web Scraping"
  ],
  "description": "Integrates Firecrawl for web scraping, crawling, search, and content extraction capabilities.",
  "name": "Firecrawl MCP Server",
  "namespace": "0xzapata",
  "repository_url": "https://github.com/mendableai/firecrawl",
  "slug": "firecrawl-mcp-server",
  "tool_names": [
    "firecrawl_check_crawl_status"
  ],
  "url": "https://glama.ai/mcp/servers/0xzapata/firecrawl-mcp-server"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | Display name of the MCP server. |
| `description` | Plain text summary of the server's purpose and functionality. |
| `namespace` | Account or organization identifier that owns the server entry. |
| `slug` | URL-safe unique identifier of the server within its namespace. |
| `repository_url` | Direct HTTPS URL to the server's source code repository. |
| `url` | Canonical web page URL for the server on Glama. |
| `categories[]` | Category tag classifying the server's domain or function. |
| `tool_names[]` | Name identifier of an individual tool provided by the server. |

### Notes

- The `server` parameter accepts either a 'namespace/slug' string or a full 'https://glama.ai/mcp/servers/...' URL.
- To find server identifiers using text queries or filters, use [glama/search-servers](search-servers.md).
- This endpoint lists tool names only; to retrieve input parameters and full tool schemas, query [glama/get-server-tools](get-server-tools.md).
- Data comes from Glama MCP Server Registry and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/glama/get-server.json`](../../../catalog/models/glama/get-server.json) · Store page: https://www.sandbase.ai/model/glama/get-server
