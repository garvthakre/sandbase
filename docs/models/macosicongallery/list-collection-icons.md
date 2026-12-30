# macOS Icon Gallery List Collection Icons API: pricing, parameters and code examples

`macosicongallery/list-collection-icons` · data API · macOS Icon Gallery · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/macos-icon-gallery.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=macosicongallery%2Flist-collection-icons#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse icons by color or category (which list_icons cannot filter), see an app's icon history from get_icon's app_id, or read a pasted collection page URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=macosicongallery%2Flist-collection-icons#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=macosicongallery%2Flist-collection-icons#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "macosicongallery/list-collection-icons", "collection": "years", "slug": "2026"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('macosicongallery/list-collection-icons', {'collection': 'years', 'slug': '2026'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("macosicongallery/list-collection-icons", {
  "collection": "years",
  "slug": "2026"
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
	result, err := c.Run(ctx, "macosicongallery/list-collection-icons", sandbase.Params{
		"collection": "years",
		"slug": "2026",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/macosicongallery/list-collection-icons` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A collection page URL, such as https://macosicongallery.com/colors/blue/.  |
| `page` | number |  | Page number; use next_page from the previous call.  |
| `slug` | string |  | Collection slug: a year, designer or developer slug, color (blue), category id (6002) or App Store app id.  |
| `collection` | string |  | Collection type.  |

## Details

This endpoint returns a paginated list of icons from a specific macOS Icon Gallery collection, sorted newest first with up to 60 items per page. Requests require either a collection type and slug—such as a year, designer, developer, color, category ID, or App Store app ID—or a full collection page URL. Each returned icon includes its name, slug ID, gallery date, icon page URL, and CDN image URL.

### Use cases

- Retrieve all historical icon versions for a single application using its App Store ID.
- Browse icons grouped by color palette to source design inspiration for themed projects.
- List icons within a specific App Store category ID, such as 6002 for Utilities.
- Inspect all application icons added to the gallery during a specific calendar year.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/macosicongallery/list-collection-icons" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"collection": "years", "slug": "2026"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `collection` | string | No | Collection type. |
| `page` | number | No | Page number; use next_page from the previous call. |
| `slug` | string | No | Collection slug: a year, designer or developer slug, color (blue), category id (6002) or App Store app id. |
| `url` | string | No | A collection page URL, such as https://macosicongallery.com/colors/blue/. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "collection": "years",
  "icons": [
    {
      "date": "2026-10-22",
      "id": "disk-master-2026-10-22",
      "image_url": "https://cdn.jim-nielsen.com/.netlify/images?url=/icongallery/macos/disk-master-2026-10-22/1024.png&w=128",
      "name": "Disk Master",
      "url": "https://www.macosicongallery.com/icons/disk-master-2026-10-22/"
    }
  ],
  "name": "2026",
  "next_page": 2,
  "observed_at_ms": 1798478104421,
  "page": 1,
  "slug": "2026",
  "source_url": "https://www.macosicongallery.com/years/2026/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `collection` | The collection category name, such as 'years' or 'colors'. |
| `name` | The display label or title of the queried collection. |
| `slug` | The collection identifier, such as a year, color name, or category ID. |
| `page` | The current page number of the returned icon list. |
| `next_page` | The page number to supply on the next request, or null if there are no more pages. |
| `icons[]` | List of icon records belonging to the requested collection page. |
| `icons[].id` | The unique slug identifier for the icon entry. |
| `icons[].name` | The application or icon display name. |
| `icons[].date` | The date the icon was added to the gallery, in YYYY-MM-DD format. |
| `icons[].image_url` | Direct CDN URL pointing to the icon image file. |

### Notes

- You can identify collections either by passing both 'collection' and 'slug' or by providing a complete collection URL in 'url'.
- Pagination is handled sequentially by passing the 'next_page' value into the 'page' parameter on subsequent calls.
- Valid collection slugs can be discovered with [macosicongallery/list-collections](list-collections.md) or from the 'app_id' field in [macosicongallery/get-icon](get-icon.md).
- Data comes from macOS Icon Gallery and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/macosicongallery/list-collection-icons.json`](../../../catalog/models/macosicongallery/list-collection-icons.json) · Store page: https://www.sandbase.ai/model/macosicongallery/list-collection-icons
