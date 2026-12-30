# Glama MCP Server Registry Get Server Tools API: pricing, parameters and code examples

`glama/get-server-tools` · data API · Glama MCP Server Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/glama-mcp-server-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=glama%2Fget-server-tools#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Use to inspect all tools exposed by an MCP server on glama.ai.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=glama%2Fget-server-tools#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=glama%2Fget-server-tools#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "glama/get-server-tools", "server": "0xzapata/firecrawl-mcp-server"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('glama/get-server-tools', {'server': '0xzapata/firecrawl-mcp-server'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("glama/get-server-tools", {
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
	result, err := c.Run(ctx, "glama/get-server-tools", sandbase.Params{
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

Same call via the path form: `POST /v1/api/glama/get-server-tools` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `server` | string | yes | Server identifier as 'namespace/slug' (e.g. '0xzapata/firecrawl-mcp-server') or full glama.ai/mcp/servers/... URL.  |

## Details

This API retrieves the Model Context Protocol (MCP) tools exposed by an indexed server on Glama, including tool names, descriptions, and direct documentation URLs. It requires a server identifier passed either as a namespace and slug pair or as a full Glama server URL.

### Use cases

- Inspecting the functions and capabilities offered by an MCP server before integrating it into an AI workflow.
- Extracting tool descriptions and parameter examples to dynamically register tool schemas with an LLM client.
- Generating direct links to individual tool schema definitions on Glama within developer dashboards.
- Auditing tool availability and total tool count after discovering a server via search.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/glama/get-server-tools" \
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
  "namespace": "0xzapata",
  "slug": "firecrawl-mcp-server",
  "tools": [
    {
      "description": "Check the status of a crawl job.Usage Example:{ \"name\": \"firecrawl_check_crawl_status\", \"arguments\": { \"id\": \"550e8400-e29b-41d4-a716-446655440000\" } }Return...",
      "name": "firecrawl_check_crawl_status",
      "url": "https://glama.ai/mcp/servers/0xzapata/firecrawl-mcp-server/tools/firecrawl_check_crawl_status"
    }
  ],
  "total": 8,
  "url": "https://glama.ai/mcp/servers/0xzapata/firecrawl-mcp-server/tools"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `namespace` | The username or organization identifier that owns the MCP server. |
| `slug` | The repository or package slug identifying the MCP server under the namespace. |
| `tools[]` | List of MCP tools made available by the server. |
| `tools[].name` | The programmatic name used to invoke the tool. |
| `tools[].description` | A summary of the tool's functionality, use cases, and example call arguments. |
| `tools[].url` | Direct URL to the individual tool's schema and details page on Glama. |
| `total` | The total number of tools exposed by the specified MCP server. |
| `url` | Direct URL to the server's full tools listing on Glama. |

### Notes

- Tool descriptions frequently contain inline usage examples with expected argument structures in JSON format.
- To view general server metadata such as GitHub stats, installation guides, or categories, use [glama/get-server](get-server.md).
- Data comes from Glama MCP Server Registry and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/glama/get-server-tools.json`](../../../catalog/models/glama/get-server-tools.json) · Store page: https://www.sandbase.ai/model/glama/get-server-tools
