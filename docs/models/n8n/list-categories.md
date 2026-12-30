# n8n Workflow Templates List Categories API: pricing, parameters and code examples

`n8n/list-categories` · data API · n8n Workflow Templates · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/n8n-workflow-templates.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=n8n%2Flist-categories#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering valid category names to pass to search_templates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=n8n%2Flist-categories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=n8n%2Flist-categories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "n8n/list-categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('n8n/list-categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("n8n/list-categories", {});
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
	result, err := c.Run(ctx, "n8n/list-categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/n8n/list-categories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Optional case-insensitive filter on category name or display name.  |

## Details

This endpoint returns a list of n8n workflow template categories along with their parent-child hierarchy. It requires no parameters by default, but accepts an optional text query to filter categories by name or display name.

### Use cases

- Finding valid category names to supply as search filters in template discovery queries.
- Building hierarchical dropdown menus or directory trees for browsing workflow templates.
- Mapping subcategories back to their primary top-level domain using parent identifiers.
- Checking whether specific workflow domains like AI or Chatbots have dedicated categories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/n8n/list-categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Optional case-insensitive filter on category name or display name. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "display_name": null,
      "id": 25,
      "name": "AI",
      "parent_id": null,
      "parent_name": null
    }
  ],
  "source_url": "https://api.n8n.io/api/templates/categories"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of template category records. |
| `items[].id` | Unique integer identifier for the category. |
| `items[].name` | Identifier name of the category, used when filtering template searches. |
| `items[].display_name` | Formatted label for user interfaces, or null if no alternate display name is set. |
| `items[].parent_id` | Integer identifier of the parent category, or null for top-level categories. |
| `items[].parent_name` | Name of the parent category, or null if the category has no parent. |
| `source_url` | Upstream URL string where the category data originated. |

### Notes

- The optional `query` parameter matches case-insensitively against both `name` and `display_name`.
- Top-level categories have `null` values for both `parent_id` and `parent_name`.
- Category names found in this response can be passed directly to [n8n/search-templates](search-templates.md) to filter workflows.
- Data comes from n8n Workflow Templates and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/n8n/list-categories.json`](../../../catalog/models/n8n/list-categories.json) · Store page: https://www.sandbase.ai/model/n8n/list-categories
