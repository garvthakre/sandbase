# Framer Marketplace Templates & Plugins List Plugins API: pricing, parameters and code examples

`framer/list-plugins` · data API · Framer Marketplace Templates & Plugins · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/framer-marketplace-templates-plugins.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=framer%2Flist-plugins#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering Framer plugins for AI, MCP, CMS, SEO, analytics, or integrations.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=framer%2Flist-plugins#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=framer%2Flist-plugins#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "framer/list-plugins"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('framer/list-plugins', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("framer/list-plugins", {});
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
	result, err := c.Run(ctx, "framer/list-plugins", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/framer/list-plugins` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum plugins to return (default 25, max 64).  |
| `query` | string |  | Optional case-insensitive filter across plugin name and slug.  |
| `category` | string |  | Optional plugin category slug (e.g. 'ai', 'cms', 'code', 'ecommerce', 'integrations', 'seo').  |

## Details

This API lists plugins available on the Framer Marketplace, providing details such as plugin names, marketplace slugs, positions, and URLs. Requests can optionally be filtered by category slug or search keyword, with configurable limits on the number of returned items.

### Use cases

- Discovering specialized plugins for AI, CMS, SEO, or ecommerce capabilities in Framer.
- Searching for a plugin by keyword to retrieve its unique marketplace slug.
- Tracking plugin rankings and positions within specific marketplace categories.
- Programmatically building a directory of available Framer integrations and extensions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/framer/list-plugins" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Optional plugin category slug (e.g. 'ai', 'cms', 'code', 'ecommerce', 'integrations', 'seo'). |
| `limit` | number | No | Maximum plugins to return (default 25, max 64). |
| `query` | string | No | Optional case-insensitive filter across plugin name and slug. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": null,
  "items": [
    {
      "name": "Tommy's MCP",
      "position": 1,
      "slug": "mcp",
      "url": "https://www.framer.com/marketplace/plugins/mcp/"
    }
  ],
  "source_url": "https://www.framer.com/marketplace/plugins/",
  "total_on_page": 64
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category` | The category slug applied to filter the results, or null if no category filter was provided. |
| `items[]` | An array of plugin objects matching the query parameters. |
| `items[].name` | The public display name of the plugin. |
| `items[].position` | The integer display rank or listing order of the plugin on the marketplace page. |
| `items[].slug` | The URL-safe identifier for the plugin. |
| `items[].url` | The absolute URL to the plugin's listing page on the Framer Marketplace. |
| `source_url` | The marketplace web page URL where these plugin listings were retrieved. |
| `total_on_page` | The total number of plugins available on the source marketplace page. |

### Notes

- The limit parameter defaults to 25 and has a maximum value of 64.
- The query parameter evaluates case-insensitive matches against both the plugin name and slug.
- Accepted category values include slugs such as 'ai', 'cms', 'code', 'ecommerce', 'integrations', and 'seo'.
- To retrieve detailed metadata for an individual plugin, query [framer/get-marketplace-item](get-marketplace-item.md) using the plugin slug.
- Data comes from Framer Marketplace Templates & Plugins and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/framer/list-plugins.json`](../../../catalog/models/framer/list-plugins.json) · Store page: https://www.sandbase.ai/model/framer/list-plugins
