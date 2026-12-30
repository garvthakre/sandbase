# Framer Marketplace Templates & Plugins List Templates API: pricing, parameters and code examples

`framer/list-templates` · data API · Framer Marketplace Templates & Plugins · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/framer-marketplace-templates-plugins.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=framer%2Flist-templates#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering Framer website templates by category or search term.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=framer%2Flist-templates#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=framer%2Flist-templates#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "framer/list-templates"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('framer/list-templates', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("framer/list-templates", {});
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
	result, err := c.Run(ctx, "framer/list-templates", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/framer/list-templates` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum templates to return (default 25, max 64).  |
| `query` | string |  | Optional case-insensitive filter across template name and slug.  |
| `category` | string |  | Optional template category slug (e.g. 'portfolio', 'saas', 'ai', 'agency', 'blog').  |

## Details

This API returns a list of website templates published on the Framer Marketplace. It accepts optional filters for category slugs, search keywords, and result count limits. All request parameters are optional.

### Use cases

- Find Framer website templates tagged under specific categories like 'saas' or 'portfolio'.
- Search for templates matching a specific keyword or brand name.
- Retrieve template slugs to query detailed metadata via downstream endpoints.
- Track ranking positions of templates listed on the Framer Marketplace directory.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/framer/list-templates" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Optional template category slug (e.g. 'portfolio', 'saas', 'ai', 'agency', 'blog'). |
| `limit` | number | No | Maximum templates to return (default 25, max 64). |
| `query` | string | No | Optional case-insensitive filter across template name and slug. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": null,
  "items": [
    {
      "name": "Künstler",
      "position": 1,
      "slug": "k-nstler",
      "url": "https://www.framer.com/marketplace/templates/k-nstler/"
    }
  ],
  "source_url": "https://www.framer.com/marketplace/templates/",
  "total_on_page": 64
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category` | The category slug applied to filter the templates, or null if no category filter was provided. |
| `items` | An array containing template records matching the request criteria. |
| `items[].name` | The display name of the template. |
| `items[].position` | The 1-based display rank of the template within the marketplace listing. |
| `items[].slug` | The URL slug identifier for the template. |
| `items[].url` | The full HTTPS link to the template's marketplace detail page. |
| `source_url` | The marketplace page URL corresponding to the listing criteria. |
| `total_on_page` | The total number of template items found on the source page. |

### Notes

- The 'limit' parameter defaults to 25 items and has a maximum value of 64.
- The 'query' parameter performs a case-insensitive search matching against both template names and slugs.
- You can use the template 'slug' returned by this endpoint to fetch full item details with [framer/get-marketplace-item](get-marketplace-item.md).
- To search marketplace extensions rather than site templates, use [framer/list-plugins](list-plugins.md).
- Data comes from Framer Marketplace Templates & Plugins and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/framer/list-templates.json`](../../../catalog/models/framer/list-templates.json) · Store page: https://www.sandbase.ai/model/framer/list-templates
