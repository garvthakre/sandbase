# shadcn/ui Search Components API: pricing, parameters and code examples

`shadcn/search-components` · data API · shadcn/ui · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/shadcn-ui.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=shadcn%2Fsearch-components#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Use to discover available shadcn/ui components and get their exact slug for get_component.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=shadcn%2Fsearch-components#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=shadcn%2Fsearch-components#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "shadcn/search-components"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('shadcn/search-components', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("shadcn/search-components", {});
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
	result, err := c.Run(ctx, "shadcn/search-components", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/shadcn/search-components` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of components to return.  |
| `query` | string |  | Optional case-insensitive substring to filter component names or file paths (e.g. 'button', 'dialog', 'table').  |
| `offset` | number |  | Zero-based pagination offset.  |

## Details

This API returns a paginated list of shadcn/ui components, including their registry slugs, implementation file paths, documentation URLs, and registry types. It accepts an optional text query to filter components, along with zero-based pagination offset and limit parameters.

### Use cases

- Look up a component's exact slug to fetch its source code using shadcn/get-component.
- Search for specific UI elements, such as tables or modals, by name or file path.
- Populate interactive component pickers or design system explorers in developer tools.
- Retrieve official documentation links and file locations for available registry components.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/shadcn/search-components" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of components to return. |
| `offset` | number | No | Zero-based pagination offset. |
| `query` | string | No | Optional case-insensitive substring to filter component names or file paths (e.g. 'button', 'dialog', 'table'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "has_next": true,
  "items": [
    {
      "docs_url": "https://ui.shadcn.com/docs/components/radix/accordion",
      "files": [
        "ui/accordion.tsx"
      ],
      "name": "accordion",
      "type": "registry:ui"
    }
  ],
  "limit": 20,
  "offset": 0,
  "total": 65
}
```

### Response fields

| Field | Meaning |
|---|---|
| `has_next` | Boolean indicating whether additional items exist beyond the current page. |
| `items[]` | List of component items matching the pagination and filter criteria. |
| `items[].docs_url` | Direct URL string pointing to the component's official documentation. |
| `items[].files[]` | Array of relative repository file paths that comprise the component. |
| `items[].name` | Unique component slug identifier used across the registry. |
| `items[].type` | Registry category string indicating the component type, such as registry:ui. |
| `limit` | Maximum number of items returned in the current page. |
| `offset` | Zero-based index of the first item returned in the current page. |
| `total` | Total number of components matching the search query. |

### Notes

- The query parameter performs a case-insensitive substring search against component names and file paths.
- Pagination is controlled using the zero-based offset and limit parameters, with has_next indicating if more records are available.
- Component slugs found in items[].name can be passed directly to [shadcn/get-component](get-component.md) to retrieve source code.
- Data comes from shadcn/ui and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/shadcn/search-components.json`](../../../catalog/models/shadcn/search-components.json) · Store page: https://www.sandbase.ai/model/shadcn/search-components
