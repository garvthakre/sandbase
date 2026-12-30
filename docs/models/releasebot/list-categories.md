# Releasebot Software Release Notes List Categories API: pricing, parameters and code examples

`releasebot/list-categories` · data API · Releasebot Software Release Notes · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/releasebot-software-release-notes.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=releasebot%2Flist-categories#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

List software categories tracked by Releasebot, including names, slugs, and member counts. Filter domains by keyword query and set limit parameters.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=releasebot%2Flist-categories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=releasebot%2Flist-categories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "releasebot/list-categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('releasebot/list-categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("releasebot/list-categories", {});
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
	result, err := c.Run(ctx, "releasebot/list-categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/releasebot/list-categories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of categories to return (default 60).  |
| `query` | string |  | Optional case-insensitive filter matching category name, slug, or description.  |

## Details

This API returns a list of software categories tracked by Releasebot, including their names, descriptions, slugs, and member counts. It requires no mandatory parameters, but accepts an optional keyword filter and a result limit.

### Use cases

- Populate category dropdowns or filter menus in a developer tool dashboard.
- Search for specific software domains by keyword before querying detailed release feeds.
- Identify categories with the highest volume of tracked tools using member counts.
- Map internal product taxonomy labels to Releasebot category slugs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/releasebot/list-categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of categories to return (default 60). |
| `query` | string | No | Optional case-insensitive filter matching category name, slug, or description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "description": "Updates for accounting, enterprise resource planning, procurement, and spend management software.",
      "member_count": 5,
      "name": "Accounting and ERP",
      "slug": "accounting-and-erp",
      "url": "https://releasebot.io/updates/categories/accounting-and-erp"
    }
  ],
  "returned": 59,
  "total_count": 59,
  "url": "https://releasebot.io/updates/categories"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of category objects matching the request parameters. |
| `items[].description` | Summary text explaining the types of software tools grouped under the category. |
| `items[].member_count` | Total number of software products or tools tracked within the category. |
| `items[].name` | Display name of the category. |
| `items[].slug` | URL-safe identifier for the category used in category-specific endpoints. |
| `items[].url` | Direct URL to the category overview page on releasebot.io. |
| `returned` | Number of category records returned in this response. |
| `total_count` | Total count of categories available that match the search filter. |
| `url` | Web address of the primary categories list page. |

### Notes

- The `limit` parameter defines the maximum number of items returned and defaults to 60 if omitted.
- The `query` parameter performs a case-insensitive match against category names, descriptions, and slugs.
- Use the `slug` values from this endpoint with [releasebot/get-category](get-category.md) to inspect detailed release notes for a single category.
- Data comes from Releasebot Software Release Notes and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/releasebot/list-categories.json`](../../../catalog/models/releasebot/list-categories.json) · Store page: https://www.sandbase.ai/model/releasebot/list-categories
