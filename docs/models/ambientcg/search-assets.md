# ambientCG CC0 materials, HDRIs Search Assets API: pricing, parameters and code examples

`ambientcg/search-assets` · data API · ambientCG CC0 materials, HDRIs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ambientcg-cc0-materials-hdris.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ambientcg%2Fsearch-assets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Finding a texture, HDRI or model: 'worn metal 4K', 'sunset HDRI', 'paving stones'.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ambientcg%2Fsearch-assets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ambientcg%2Fsearch-assets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ambientcg/search-assets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ambientcg/search-assets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ambientcg/search-assets", {});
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
	result, err := c.Run(ctx, "ambientcg/search-assets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ambientcg/search-assets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Keywords, all must match (title and tags), e.g. 'worn metal', 'bark moss'.  |
| `url` | string |  | An https://ambientcg.com/list?... page (q, type, category, collection, sort); explicit fields win. Pattern: ^https?://.  |
| `date` | string |  | Only assets released on this day. Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `sort` | string |  | Default popular.  |
| `type` | array |  | Asset types, any of. material = PBR texture set, hdri = environment panorama, 3d-model, terrain, substance (.sbsar), decal, atlas, plain-image, brush, hdri-element.  |
| `limit` | number |  | Assets per page, default 20, max 50.  |
| `offset` | number |  | Assets to skip; pass next_offset for the next page.  |
| `category` | array |  | Category ids, any of, e.g. Metal, PavingStones, DaySkyHDRI (see list_categories). Case-insensitive.  |
| `technique` | string |  | Creation technique.  |
| `collection` | string |  | Collection id, e.g. kitchen (see list_collections). Pattern: ^[A-Za-z0-9-]{1,64}$.  |

## Details

This API searches the ambientCG catalog of CC0 assets, including PBR materials, HDRIs, and 3D models. It accepts queries based on keywords, categories, asset types, collections, creation techniques, or release dates. Each result returns metadata such as asset dimensions, tags, download statistics, and direct URLs for file packages across resolutions and formats.

### Use cases

- Locating specific PBR texture sets by keyword matching, such as worn metal or paving stones.
- Filtering environment panoramic HDRIs for game development and 3D scene rendering.
- Browsing assets by creation technique, such as photogrammetry or procedural generation.
- Importing search parameters directly from an ambientCG list page URL.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ambientcg/search-assets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | array<string> | No | Category ids, any of, e.g. Metal, PavingStones, DaySkyHDRI (see list_categories). Case-insensitive. |
| `collection` | string | No | Collection id, e.g. kitchen (see list_collections). Pattern: ^[A-Za-z0-9-]{1,64}$. |
| `date` | string | No | Only assets released on this day. Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `limit` | number | No | Assets per page, default 20, max 50. |
| `offset` | number | No | Assets to skip; pass next_offset for the next page. |
| `q` | string | No | Keywords, all must match (title and tags), e.g. 'worn metal', 'bark moss'. |
| `sort` | string | No | Default popular. |
| `technique` | string | No | Creation technique. |
| `type` | array<string> | No | Asset types, any of. material = PBR texture set, hdri = environment panorama, 3d-model, terrain, substance (.sbsar), decal, atlas, plain-image, brush, hdri-element. |
| `url` | string | No | An https://ambientcg.com/list?... page (q, type, category, collection, sort); explicit fields win. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "assets": [
    {
      "author": {
        "name": "ambientCG",
        "url": "https://ambientcg.com/"
      },
      "dimensions": null,
      "download_count": 23665,
      "downloads": [
        {
          "attribute": "1K-JPG",
          "extension": "zip",
          "image_format": "JPG",
          "level_of_detail": null,
          "resolution": "1K",
          "size_bytes": 5683438,
          "url": "https://ambientcg.com/get?file=Facade021A_1K-JPG.zip",
          "variant": null
        }
      ],
      "id": "Facade021A",
      "license": {
        "attribution_required": false,
        "attribution_text": "Created using Facade 021 A from ambientCG.com, licensed under the Creative Commons CC0 1.0 Universal License.",
        "commercial_use_allowed": true,
        "id": "CC0-1.0",
        "label": "Creative Commons CC0 1.0 Universal",
        "terms_url": "https://docs.ambientcg.com/license/",
        "url": "https://creativecommons.org/publicdomain/zero/1.0/"
      },
      "page_url": "https://ambientcg.com/view?id=Facade021A",
      "release_date": "2026-12-07",
      "tags": [
        "021"
      ],
      "technique": "surface-fully-procedural",
      "thumbnail_url": "https://acg-media.struffelproductions.com/file/ambientCG-Web/media/thumbnail/512-PNG/Facade021A.png",
      "title": "Facade 021 A",
      "type": "material"
    }
  ],
  "limit": 20,
  "next_offset": 20,
  "observed_at_ms": 1798475629187,
  "offset": 0,
  "source_url": "https://ambientcg.com/api/v3/assets?sort=popular&limit=20&offset=0&include=type,releaseDate,title,tags,dimensions,downloadStatistics,technique,downloads,thum...",
  "total_results": 2975
}
```

### Response fields

| Field | Meaning |
|---|---|
| `assets[].id` | Unique identifier for the asset, used to construct page links and fetch individual records. |
| `assets[].title` | Human-readable display name of the asset. |
| `assets[].type` | Category of the asset, such as material, hdri, or 3d-model. |
| `assets[].technique` | Method used to generate the asset, such as surface-fully-procedural or surface-photogrammetry. |
| `assets[].download_count` | Total recorded downloads for this asset across all formats. |
| `assets[].dimensions` | Physical dimensions object containing width, height, and depth measurements, or null if not applicable. |
| `assets[].downloads[].resolution` | Resolution label for the file archive, such as 1K, 2K, or 4K. |
| `assets[].downloads[].size_bytes` | Archive file size measured in bytes. |
| `assets[].downloads[].url` | Direct download URL for the packaged asset archive. |
| `total_results` | Total number of assets matching the query across all pages. |

### Notes

- Pagination is handled via offset and limit, with a default of 20 and a maximum of 50 items per request; pass next_offset into offset to fetch subsequent pages.
- Valid category and collection identifiers can be retrieved using [ambientcg/list-categories](list-categories.md) and [ambientcg/list-collections](list-collections.md).
- Passing an ambientcg.com/list URL into the url parameter automatically populates search filters, though explicitly declared parameters take precedence.
- Searches that yield no matching assets return an empty assets array with total_results set to 0.
- Data comes from ambientCG CC0 materials, HDRIs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ambientcg/search-assets.json`](../../../catalog/models/ambientcg/search-assets.json) · Store page: https://www.sandbase.ai/model/ambientcg/search-assets
