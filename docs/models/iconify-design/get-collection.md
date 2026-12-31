# Iconify Collection Contents API: pricing, parameters and code examples

`iconify-design/get-collection` · data API · Iconify · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/iconify.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=iconify-design%2Fget-collection#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Listing the icon names and categories inside a specific icon set such as lucide, mdi, or tabler.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=iconify-design%2Fget-collection#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=iconify-design%2Fget-collection#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "iconify-design/get-collection", "prefix": "lucide"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('iconify-design/get-collection', {'prefix': 'lucide'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("iconify-design/get-collection", {
  "prefix": "lucide"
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
	result, err := c.Run(ctx, "iconify-design/get-collection", sandbase.Params{
		"prefix": "lucide",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/iconify-design/get-collection` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of uncategorized icon names to return (default 100, max 500).  |
| `prefix` | string | yes | Collection prefix (e.g. lucide, mdi, heroicons, tabler).  |

## Details

This API returns metadata, categories, and icon names for a specific Iconify icon set. It requires a collection prefix string such as 'lucide' or 'mdi' and accepts an optional limit parameter for uncategorized icons.

### Use cases

- Displaying all available icon names within a specific icon set inside a UI component picker.
- Checking the total count of icons available in a collection before downloading assets.
- Fetching categorization structures for icon packs that organize icons by topic.
- Retrieving valid icon identifier strings to pass directly to icon rendering components.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/iconify-design/get-collection" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prefix": "lucide"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of uncategorized icon names to return (default 100, max 500). |
| `prefix` | string | Yes | Collection prefix (e.g. lucide, mdi, heroicons, tabler). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [],
  "prefix": "lucide",
  "source_url": "https://api.iconify.design/collection?prefix=lucide",
  "title": "Lucide",
  "total": 2204,
  "uncategorized": [
    "a-arrow-down"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `prefix` | The unique short identifier string for the icon collection. |
| `title` | The human-readable display name of the icon collection. |
| `total` | The total number of icons contained in the collection. |
| `categories` | A list of category groupings or category names defined for the collection. |
| `uncategorized` | An array of icon name strings that do not belong to any specific category. |
| `uncategorized[]` | A single icon name identifier within the uncategorized icon list. |
| `source_url` | The URL endpoint where the raw collection data was retrieved. |

### Notes

- The `limit` parameter caps the number of items returned in `uncategorized`, defaulting to 100 with a maximum of 500.
- Collections without defined category groupings return an empty array for `categories`.
- To discover valid prefixes, use [iconify-design/list-collections](list-collections.md), or fetch icon SVG data using [iconify-design/get-icons](get-icons.md).
- Data comes from Iconify and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/iconify-design/get-collection.json`](../../../catalog/models/iconify-design/get-collection.json) · Store page: https://www.sandbase.ai/model/iconify-design/get-collection
