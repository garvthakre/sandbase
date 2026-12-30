# Iconify Search Icons API: pricing, parameters and code examples

`iconify-design/search-icons` · data API · Iconify · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/iconify.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=iconify-design%2Fsearch-icons#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding vector icons by keyword across all Iconify icon sets or within a specific icon set prefix.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=iconify-design%2Fsearch-icons#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=iconify-design%2Fsearch-icons#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "iconify-design/search-icons", "query": "lucide"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('iconify-design/search-icons', {'query': 'lucide'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("iconify-design/search-icons", {
  "query": "lucide"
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
	result, err := c.Run(ctx, "iconify-design/search-icons", sandbase.Params{
		"query": "lucide",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/iconify-design/search-icons` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of icons to return (default 32, max 100).  |
| `query` | string | yes | Search keywords (e.g. home, arrow, calendar, database).  |
| `start` | number |  | 0-based pagination offset (default 0).  |
| `prefix` | string |  | Optional single icon set prefix to restrict results (e.g. lucide, mdi, heroicons).  |
| `category` | string |  | Optional collection category filter (e.g. General, UI 24px, Material).  |

## Details

This API searches vector icons across Iconify collections based on text keywords, returning matching icon metadata and direct SVG image URLs. It requires a `query` string and accepts optional filters for collection prefixes, categories, and pagination limits.

### Use cases

- Powering an in-app icon picker where users search for icons by keyword.
- Restricting icon discovery to a single design system by filtering with the collection prefix.
- Fetching direct SVG URLs to dynamically render vector icons in web applications.
- Browsing available icons within specific categories like Material or UI 24px.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/iconify-design/search-icons" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "lucide"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Optional collection category filter (e.g. General, UI 24px, Material). |
| `limit` | number | No | Maximum number of icons to return (default 32, max 100). |
| `prefix` | string | No | Optional single icon set prefix to restrict results (e.g. lucide, mdi, heroicons). |
| `query` | string | Yes | Search keywords (e.g. home, arrow, calendar, database). |
| `start` | number | No | 0-based pagination offset (default 0). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "icons": [
    {
      "id": "simple-icons:lucide",
      "name": "lucide",
      "prefix": "simple-icons",
      "svg_url": "https://api.iconify.design/simple-icons/lucide.svg"
    }
  ],
  "query": "lucide",
  "source_url": "https://api.iconify.design/search?query=lucide&limit=32",
  "start": 0,
  "total": 3
}
```

### Response fields

| Field | Meaning |
|---|---|
| `icons[]` | List of icon objects matching the search query. |
| `icons[].id` | Unique icon identifier formatted as collection prefix and icon name separated by a colon. |
| `icons[].name` | Name of the icon within its parent collection. |
| `icons[].prefix` | Short code identifying the icon collection the icon belongs to. |
| `icons[].svg_url` | Direct HTTPS URL to retrieve the raw SVG vector file. |
| `query` | Search query string applied to the search request. |
| `source_url` | Upstream search URL containing the applied query parameters. |
| `start` | Zero-based pagination offset index for the current page. |
| `total` | Total count of icons matching the search criteria across all pages. |

### Notes

- Pagination is controlled using the `start` offset (default 0) and `limit` count (default 32, maximum 100).
- Results can be narrowed to a specific icon set using the `prefix` parameter (such as `mdi` or `lucide`).
- Use [iconify-design/get-icons](get-icons.md) to fetch complete icon definitions or batch data for the returned icon IDs.
- Data comes from Iconify and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/iconify-design/search-icons.json`](../../../catalog/models/iconify-design/search-icons.json) · Store page: https://www.sandbase.ai/model/iconify-design/search-icons
