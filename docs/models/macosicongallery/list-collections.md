# macOS Icon Gallery List Collections API: pricing, parameters and code examples

`macosicongallery/list-collections` · data API · macOS Icon Gallery · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/macos-icon-gallery.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=macosicongallery%2Flist-collections#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the slug of a color, category, year, designer, developer or app to pass to list_collection_icons or list_icons, or rank designers and developers by gallery icons.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=macosicongallery%2Flist-collections#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=macosicongallery%2Flist-collections#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "macosicongallery/list-collections", "collection": "years"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('macosicongallery/list-collections', {'collection': 'years'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("macosicongallery/list-collections", {
  "collection": "years"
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
	result, err := c.Run(ctx, "macosicongallery/list-collections", sandbase.Params{
		"collection": "years",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/macosicongallery/list-collections` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page number for designers, developers and apps; use next_page.  |
| `collection` | string | yes | Collection type.  |

## Details

Returns a list of index entries and their icon counts for a specified collection in the macOS Icon Gallery. It requires a collection type, such as years, colors, categories, designers, developers, or apps, along with an optional page number.

### Use cases

- Look up collection slugs to pass into [macosicongallery/list-collection-icons](list-collection-icons.md).
- Rank icon designers or developers by their total published icon counts.
- Retrieve category and color slugs for icon filtering in [macosicongallery/list-icons](list-icons.md).
- Audit the distribution of icons published across different release years.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/macosicongallery/list-collections" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"collection": "years"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `collection` | string | Yes | Collection type. |
| `page` | number | No | Page number for designers, developers and apps; use next_page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "collection": "years",
  "entries": [
    {
      "count": 185,
      "name": "2026",
      "slug": "2026",
      "url": "https://www.macosicongallery.com/years/2026/"
    }
  ],
  "next_page": null,
  "observed_at_ms": 1798475493395,
  "page": 1,
  "source_url": "https://www.macosicongallery.com/years/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `collection` | The collection type requested, such as years, colors, or apps. |
| `entries[].count` | The total number of icons associated with this specific entry. |
| `entries[].name` | The human-readable display name of the collection item. |
| `entries[].slug` | The URL-safe identifier for the item, used to filter icons in other endpoints. |
| `entries[].url` | The full web URL pointing to the item's page on the gallery website. |
| `next_page` | The integer number for the next page, or null if there are no additional pages. |
| `observed_at_ms` | Timestamp marking when the data was retrieved, formatted as milliseconds since Unix epoch. |
| `page` | The current page number of the returned results. |
| `source_url` | The full web URL of the collection index page that was crawled. |

### Notes

- Collections for years, colors, and App Store categories are returned on a single page, meaning next_page is always null for these types.
- Collections for designers, developers, and apps return up to 20 entries per page sorted by icon count in descending order.
- Pass the returned entries[].slug into [macosicongallery/list-collection-icons](list-collection-icons.md) to fetch all icons belonging to that collection entry.
- Data comes from macOS Icon Gallery and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/macosicongallery/list-collections.json`](../../../catalog/models/macosicongallery/list-collections.json) · Store page: https://www.sandbase.ai/model/macosicongallery/list-collections
