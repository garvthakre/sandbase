# Glama MCP Server Registry List Categories API: pricing, parameters and code examples

`glama/list-categories` · data API · Glama MCP Server Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/glama-mcp-server-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=glama%2Flist-categories#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Use to browse available MCP server categories on glama.ai.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=glama%2Flist-categories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=glama%2Flist-categories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "glama/list-categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('glama/list-categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("glama/list-categories", {});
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
	result, err := c.Run(ctx, "glama/list-categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/glama/list-categories` with the body above minus `model`.

## Details

This API returns the full list of Model Context Protocol (MCP) server categories from the Glama registry. It provides the display name, URL-friendly slug, and website link for each category. The endpoint requires no input parameters or request body.

### Use cases

- Populate category navigation menus and filter dropdowns in an MCP browser interface.
- Obtain valid category slugs to construct targeted queries in [glama/search-servers](search-servers.md).
- Audit the taxonomy and total number of MCP server categories tracked by Glama.
- Generate direct links to category overview pages on glama.ai.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/glama/list-categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "name": "Aerospace & Astrodynamics",
      "slug": "aerospace-and-astrodynamics",
      "url": "https://glama.ai/mcp/categories/aerospace-and-astrodynamics"
    }
  ],
  "total": 88
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories` | List of all MCP server categories registered in the directory. |
| `categories[].name` | The human-readable display name of the category. |
| `categories[].slug` | The URL-safe string identifier for the category. |
| `categories[].url` | The absolute HTTPS URL pointing to the category page on glama.ai. |
| `total` | The total number of categories returned in the response. |

### Notes

- The endpoint does not accept any request parameters or pagination arguments.
- All available categories are returned in a single response array.
- Category slugs can be paired with [glama/search-servers](search-servers.md) to locate specific servers within a topic.
- Data comes from Glama MCP Server Registry and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/glama/list-categories.json`](../../../catalog/models/glama/list-categories.json) · Store page: https://www.sandbase.ai/model/glama/list-categories
