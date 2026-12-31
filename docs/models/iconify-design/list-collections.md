# Iconify Collections Directory API: pricing, parameters and code examples

`iconify-design/list-collections` · data API · Iconify · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/iconify.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=iconify-design%2Flist-collections#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering available open-source icon libraries, licenses, and prefixes on Iconify.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=iconify-design%2Flist-collections#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=iconify-design%2Flist-collections#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "iconify-design/list-collections"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('iconify-design/list-collections', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("iconify-design/list-collections", {});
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
	result, err := c.Run(ctx, "iconify-design/list-collections", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/iconify-design/list-collections` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of collections to return (default 50, max 300).  |
| `query` | string |  | Optional case-insensitive filter matching collection prefix, name, or author.  |
| `category` | string |  | Optional case-insensitive category filter.  |

## Details

This API lists icon sets hosted on Iconify, returning collection metadata such as author details, licenses, total icon counts, and sample icon names. It accepts optional filter parameters for search queries, categories, and result limits.

### Use cases

- Populate an icon library picker or dropdown menu in a design tool or website builder.
- Filter and identify icon sets that use specific open-source licenses like MIT or Apache.
- Search for icon collections matching a specific style, category, or author name.
- Discover valid collection prefixes to query icons with downstream endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/iconify-design/list-collections" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Optional case-insensitive category filter. |
| `limit` | number | No | Maximum number of collections to return (default 50, max 300). |
| `query` | string | No | Optional case-insensitive filter matching collection prefix, name, or author. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": null,
  "collections": [
    {
      "author_name": "IconMind",
      "author_url": "https://github.com/Iconmind/iconmind",
      "category": "UI 24px",
      "license_spdx": "MIT",
      "license_title": "MIT",
      "name": "IconMind",
      "palette": false,
      "prefix": "iconmind",
      "samples": [
        "agent-outline-regular"
      ],
      "total": 31722
    }
  ],
  "query": null,
  "source_url": "https://api.iconify.design/collections",
  "total_matches": 296
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_matches` | The total number of collections matching the filter criteria across the entire dataset. |
| `source_url` | The upstream Iconify API URL used to fetch the collection data. |
| `collections[].name` | The display name of the icon collection. |
| `collections[].prefix` | The unique identifier prefix for the icon collection used when requesting icons. |
| `collections[].total` | The total number of individual icons available in the collection. |
| `collections[].author_name` | The name of the collection's creator or maintainer. |
| `collections[].license_spdx` | The SPDX license identifier associated with the collection, such as MIT. |
| `collections[].palette` | A boolean indicating whether the collection contains multicolored icons (true) or monochrome icons (false). |
| `collections[].samples[]` | A sample icon name from the collection that can be used for previews. |

### Notes

- The 'limit' parameter defaults to 50 items and accepts a maximum value of 300.
- The 'query' and 'category' filters are case-insensitive and return null in the response when omitted.
- Use the returned collection 'prefix' with [iconify-design/get-collection](get-collection.md) to load complete collection metadata or [iconify-design/get-icons](get-icons.md) to fetch specific icon data.
- Data comes from Iconify and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/iconify-design/list-collections.json`](../../../catalog/models/iconify-design/list-collections.json) · Store page: https://www.sandbase.ai/model/iconify-design/list-collections
