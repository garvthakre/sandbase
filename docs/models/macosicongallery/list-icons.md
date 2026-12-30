# macOS Icon Gallery List Icons API: pricing, parameters and code examples

`macosicongallery/list-icons` · data API · macOS Icon Gallery · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/macos-icon-gallery.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=macosicongallery%2Flist-icons#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find an app's icon or its history, list recent or year-filtered icons, or list a designer's or developer's icons.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=macosicongallery%2Flist-icons#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=macosicongallery%2Flist-icons#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "macosicongallery/list-icons"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('macosicongallery/list-icons', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("macosicongallery/list-icons", {});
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
	result, err := c.Run(ctx, "macosicongallery/list-icons", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/macosicongallery/list-icons` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Only icons the gallery files under this year (2011 onward).  |
| `limit` | number |  | Icons per page.  |
| `query` | string |  | Case-insensitive substring of the app, designer or developer name, at least two characters. Omit to list everything.  |
| `offset` | number |  | Matching icons to skip; use next_offset from the previous page.  |
| `designer` | string |  | Designer slug, as returned in designer_id or by list_collections designers. Pattern: ^[a-z0-9][a-z0-9-]{0,79}$.  |
| `developer` | string |  | Developer slug, as returned in developer_id or by list_collections developers. Pattern: ^[a-z0-9][a-z0-9-]{0,79}$.  |

## Details

This API lists and searches the curated macOS Icon Gallery catalog of app icons sorted newest first. It returns icon metadata including app names, gallery dates, designer and developer credits, and image preview links. You can filter the catalog by text query, publication year, or specific designer and developer slugs, and navigate results using offset-based pagination.

### Use cases

- Search for specific macOS app icons by application name.
- Browse all icon contributions credited to a specific designer or developer slug.
- Retrieve all cataloged macOS application icons released in a given year.
- Fetch recent additions to the gallery to display thumbnail previews in an interface.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/macosicongallery/list-icons" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `designer` | string | No | Designer slug, as returned in designer_id or by list_collections designers. Pattern: ^[a-z0-9][a-z0-9-]{0,79}$. |
| `developer` | string | No | Developer slug, as returned in developer_id or by list_collections developers. Pattern: ^[a-z0-9][a-z0-9-]{0,79}$. |
| `limit` | number | No | Icons per page. |
| `offset` | number | No | Matching icons to skip; use next_offset from the previous page. |
| `query` | string | No | Case-insensitive substring of the app, designer or developer name, at least two characters. Omit to list everything. |
| `year` | number | No | Only icons the gallery files under this year (2011 onward). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "designer": null,
  "developer": null,
  "icons": [
    {
      "date": "2026-10-22",
      "designer": "Hugo Santos",
      "designer_id": "hugo-santos",
      "developer": "Sascha Simon",
      "developer_id": "sascha-simon",
      "id": "disk-master-2026-10-22",
      "image_url": "https://cdn.jim-nielsen.com/.netlify/images?url=/icongallery/macos/disk-master-2026-10-22/1024.png&w=128",
      "name": "Disk Master",
      "url": "https://www.macosicongallery.com/icons/disk-master-2026-10-22/",
      "year": 2026
    }
  ],
  "limit": 20,
  "next_offset": 20,
  "observed_at_ms": 1798475492869,
  "offset": 0,
  "query": null,
  "source_url": "https://www.macosicongallery.com/search/data.json",
  "total": 1350,
  "year": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `icons[].id` | Unique slug identifier for the icon entry, combining app name and gallery date. |
| `icons[].name` | Display name of the macOS application. |
| `icons[].date` | Publication date in the gallery, formatted as YYYY-MM-DD. |
| `icons[].year` | Four-digit calendar year associated with the icon entry. |
| `icons[].designer` | Full name of the icon designer, or null if uncredited. |
| `icons[].designer_id` | URL-friendly slug for the designer, used for filtering queries. |
| `icons[].developer` | Full name of the app developer, or null if uncredited. |
| `icons[].developer_id` | URL-friendly slug for the developer, used for filtering queries. |
| `icons[].image_url` | Direct CDN URL pointing to the icon's image asset. |
| `total` | Total count of icons matching the given filter criteria. |

### Notes

- Pagination is controlled using `limit` and `offset`; supply the returned `next_offset` value to fetch subsequent pages.
- The `query` parameter requires at least two characters and checks substrings across app, designer, and developer names.
- To obtain categories, dominant colors, and full-resolution image links for an individual icon, pass `icons[].id` to [macosicongallery/get-icon](get-icon.md).
- Data comes from macOS Icon Gallery and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/macosicongallery/list-icons.json`](../../../catalog/models/macosicongallery/list-icons.json) · Store page: https://www.sandbase.ai/model/macosicongallery/list-icons
