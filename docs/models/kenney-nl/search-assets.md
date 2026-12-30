# Kenney game assets Search Assets API: pricing, parameters and code examples

`kenney-nl/search-assets` · data API · Kenney game assets · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kenney-game-assets.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kenney-nl%2Fsearch-assets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find pack slugs for get_asset.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kenney-nl%2Fsearch-assets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kenney-nl%2Fsearch-assets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kenney-nl/search-assets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kenney-nl/search-assets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kenney-nl/search-assets", {});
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
	result, err := c.Run(ctx, "kenney-nl/search-assets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kenney-nl/search-assets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tag` | string |  | Tag facet: one lowercase tag as shown on asset pages (furniture, interior, pixel, sci-fi, ...). Pattern: ^[a-z0-9][a-z0-9-]{0,39}$.  |
| `page` | number |  | 1-based page number; take it from the previous page's `next_page`.  |
| `sort` | string |  | Sort order: release date, latest change (site default without a keyword), popularity, download count, file quantity, or name. Omit to keep the site default (relevance when `query` is set).  |
| `query` | string |  | Keyword; the site matches it against pack names and tags (e.g. `furniture` also returns packs tagged furniture).  |
| `series` | string |  | Series facet, display-cased as the site shows it (Tiny, City, Mini, Board Games, Input Prompts, Modular, ...). Pattern: ^[A-Za-z0-9][A-Za-z0-9 &'()-]{0,59}$.  |
| `category` | string |  | Category facet, exactly as the site spells it.  |

## Details

This API searches Kenney's catalog of game asset packs and returns matching pack names, categories, thumbnails, and slugs. It accepts optional filters including free-text keyword queries, category facets (2D, 3D, Audio, Textures), specific tags, named series, and sort order parameters.

### Use cases

- Discover asset pack slugs to retrieve detailed file lists and downloads via get-asset.
- Filter the catalog by specific categories such as 2D or 3D to populate asset selection tools.
- Search for specific item types or themes using keywords and tags like pixel or sci-fi.
- Browse asset packs grouped under a unified collection series such as Tiny or Input Prompts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kenney-nl/search-assets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Category facet, exactly as the site spells it. |
| `page` | number | No | 1-based page number; take it from the previous page's `next_page`. |
| `query` | string | No | Keyword; the site matches it against pack names and tags (e.g. `furniture` also returns packs tagged furniture). |
| `series` | string | No | Series facet, display-cased as the site shows it (Tiny, City, Mini, Board Games, Input Prompts, Modular, ...). Pattern: ^[A-Za-z0-9][A-Za-z0-9 &'()-]{0,59}$. |
| `sort` | string | No | Sort order: release date, latest change (site default without a keyword), popularity, download count, file quantity, or name. Omit to keep the site default (relevance when `query` is set). |
| `tag` | string | No | Tag facet: one lowercase tag as shown on asset pages (furniture, interior, pixel, sci-fi, ...). Pattern: ^[a-z0-9][a-z0-9-]{0,39}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 19,
  "items": [
    {
      "category": "3D",
      "name": "Brick Kit",
      "series": null,
      "slug": "brick-kit",
      "thumbnail_url": "https://kenney.nl/media/pages/assets/brick-kit/9127eb4267-1798455169/sample-400x-q86.webp",
      "url": "https://kenney.nl/assets/brick-kit"
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798475648190,
  "page": 1,
  "source_url": "https://kenney.nl/assets",
  "total_pages": 11
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of asset packs returned on the current page. |
| `items[].name` | Display title of the asset pack. |
| `items[].category` | Asset category facet, such as 2D, 3D, Audio, or Textures. |
| `items[].series` | Name of the series the pack belongs to, or null if standalone. |
| `items[].slug` | URL-safe identifier used to fetch full pack details. |
| `items[].thumbnail_url` | Direct URL to the preview thumbnail image for the pack. |
| `items[].url` | Web address of the asset pack's page on the Kenney website. |
| `page` | Current 1-based page number. |
| `next_page` | 1-based number for the subsequent page, or null if there are no more pages. |
| `total_pages` | Total number of result pages matching the current search criteria. |

### Notes

- Paginate by setting `page` to the value of `next_page` until `next_page` is null; requesting a page beyond `total_pages` returns an invalid input error.
- Pass the returned `items[].slug` values into [kenney-nl/get-asset](get-asset.md) to access complete pack files and metadata.
- Unreleased placeholders are excluded from search results; query kenney-nl/upcoming-assets to view preview listings.
- Data comes from Kenney game assets and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kenney-nl/search-assets.json`](../../../catalog/models/kenney-nl/search-assets.json) · Store page: https://www.sandbase.ai/model/kenney-nl/search-assets
