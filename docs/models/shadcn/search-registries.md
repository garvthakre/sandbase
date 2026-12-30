# shadcn/ui Search Registries API: pricing, parameters and code examples

`shadcn/search-registries` · data API · shadcn/ui · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/shadcn-ui.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=shadcn%2Fsearch-registries#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Use to discover third-party shadcn-compatible component libraries and registries.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=shadcn%2Fsearch-registries#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=shadcn%2Fsearch-registries#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "shadcn/search-registries"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('shadcn/search-registries', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("shadcn/search-registries", {});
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
	result, err := c.Run(ctx, "shadcn/search-registries", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/shadcn/search-registries` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of registries to return.  |
| `query` | string |  | Optional case-insensitive substring matched against registry name, description, or homepage.  |
| `offset` | number |  | Zero-based pagination offset.  |

## Details

This API searches the official directory of community and third-party shadcn/ui component registries. It returns registry metadata, including endpoint URL templates, homepage links, descriptions, item counts, and health statuses. Requests can filter results using an optional text query and page through records with offset and limit parameters.

### Use cases

- Discovering third-party component registries compatible with shadcn/ui.
- Locating registry URL templates required to install external components via CLI tools.
- Auditing community registries by checking their current operational health status.
- Filtering registries by keyword to find collections tailored to specific design aesthetics or frameworks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/shadcn/search-registries" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of registries to return. |
| `offset` | number | No | Zero-based pagination offset. |
| `query` | string | No | Optional case-insensitive substring matched against registry name, description, or homepage. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "has_next": true,
  "items": [
    {
      "description": "Expressive React components with organic shapes, purposeful motion, and source you can make your own.",
      "health_status": "healthy",
      "homepage": "https://cojeev.com/ui",
      "item_count": 1876,
      "name": "@000h-cojeev",
      "url": "https://cojeev.com/ui/r/{name}.json"
    }
  ],
  "limit": 20,
  "offset": 0,
  "total": 740
}
```

### Response fields

| Field | Meaning |
|---|---|
| `has_next` | Boolean indicating whether additional registry records exist beyond the current page. |
| `items[].name` | The unique identifier or handle for the registry, typically prefixed with an '@' symbol. |
| `items[].description` | A brief text summary of the components, visual style, or scope provided by the registry. |
| `items[].health_status` | The current operational state of the registry, such as "healthy". |
| `items[].homepage` | The HTTP or HTTPS URL to the registry's documentation or preview website. |
| `items[].item_count` | The total number of components and blocks available within this registry. |
| `items[].url` | The parameterized endpoint URL template used to fetch component JSON definitions (containing '{name}'). |
| `limit` | The maximum number of registry results returned in this response page. |
| `offset` | The zero-based index of the first item returned relative to the total dataset. |
| `total` | The total count of registries matching the search criteria. |

### Notes

- Pagination is handled via zero-based 'offset' and numeric 'limit' query parameters.
- The 'query' parameter performs a case-insensitive substring match against the registry's name, description, and homepage.
- To search for specific elements across registries rather than directory sources, use [shadcn/search-components](search-components.md).
- Data comes from shadcn/ui and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/shadcn/search-registries.json`](../../../catalog/models/shadcn/search-registries.json) · Store page: https://www.sandbase.ai/model/shadcn/search-registries
