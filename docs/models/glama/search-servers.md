# Glama MCP Server Registry Search Servers API: pricing, parameters and code examples

`glama/search-servers` · data API · Glama MCP Server Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/glama-mcp-server-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=glama%2Fsearch-servers#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Start here to discover MCP servers on glama.ai and obtain namespace/slug identifiers for get_server and get_server_tools.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=glama%2Fsearch-servers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=glama%2Fsearch-servers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "glama/search-servers"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('glama/search-servers', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("glama/search-servers", {});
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
	result, err := c.Run(ctx, "glama/search-servers", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/glama/search-servers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of servers to return.  |
| `query` | string |  | Optional search keyword (e.g. 'firecrawl', 'github', 'postgres').  |

## Details

This API searches and lists Model Context Protocol (MCP) servers registered on Glama. It accepts an optional keyword search query and a limit parameter to restrict the result size. It returns an array of server entries including their namespace, slug, display name, categories, description, and profile URL.

### Use cases

- Find MCP servers matching specific integration keywords like database or web scraping tools.
- Retrieve namespace and slug identifiers required to inspect server metadata with [glama/get-server](get-server.md).
- Obtain target server identifiers to inspect exposed tool definitions with [glama/get-server-tools](get-server-tools.md).
- Browse the general MCP server directory by omitting the search query.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/glama/search-servers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of servers to return. |
| `query` | string | No | Optional search keyword (e.g. 'firecrawl', 'github', 'postgres'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "categories": [
        "AI & Machine Learning"
      ],
      "description": null,
      "name": "SynapCores MCP Server",
      "namespace": "SynapCores",
      "slug": "synapcores-mcp",
      "url": "https://glama.ai/mcp/servers/SynapCores/synapcores-mcp"
    }
  ],
  "total": 20
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of MCP server objects matching the search criteria or browse parameters. |
| `items[].categories[]` | Category tag assigned to the server, indicating its functional domain. |
| `items[].description` | Text description of the MCP server, or null if no summary was provided. |
| `items[].name` | Display name of the MCP server. |
| `items[].namespace` | Publisher or organization identifier under which the server is registered. |
| `items[].slug` | URL-safe unique identifier for the server within its namespace. |
| `items[].url` | Full web URL to the MCP server listing on glama.ai. |
| `total` | Number of server records returned in the current response. |

### Notes

- The `query` parameter is optional; submitting an empty request body returns general server listings.
- The `namespace` and `slug` values can be passed directly to [glama/get-server](get-server.md) and [glama/get-server-tools](get-server-tools.md).
- The `description` field will return `null` if the publisher has not provided a text description.
- Use the `limit` integer parameter in the request body to cap the number of returned servers.
- Data comes from Glama MCP Server Registry and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/glama/search-servers.json`](../../../catalog/models/glama/search-servers.json) · Store page: https://www.sandbase.ai/model/glama/search-servers
