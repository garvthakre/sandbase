# Sketchfab Search Models API: pricing, parameters and code examples

`sketchfab/search-models` · data API · Sketchfab · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sketchfab.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sketchfab%2Fsearch-models#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search 3D models by query, tags, license, and face count. Get polygon counts, creator details, thumbnails, and attribution text.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sketchfab%2Fsearch-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sketchfab%2Fsearch-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sketchfab/search-models", "count": 5, "downloadable": true, "query": "chair"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sketchfab/search-models', {'count': 5, 'downloadable': True, 'query': 'chair'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sketchfab/search-models", {
  "count": 5,
  "downloadable": true,
  "query": "chair"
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
	result, err := c.Run(ctx, "sketchfab/search-models", sandbase.Params{
		"count": 5,
		"downloadable": true,
		"query": "chair",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sketchfab/search-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A sketchfab.com/search?q=..., /tags/{tag} or /3d-models/categories/{slug} URL; explicit inputs override its filters.  |
| `sort` | string |  | Default relevance.  |
| `tags` | array |  | Tag slugs, e.g. ["lowpoly"].  |
| `user` | string |  | Only models by this username.  |
| `count` | number |  | Results per page, default 24.  |
| `query` | string |  | Free text, e.g. chair.  |
| `cursor` | string |  | next_cursor of the previous page.  |
| `license` | string |  | One licence slug: by (CC BY), by-sa, by-nd, by-nc, by-nc-sa, by-nc-nd, cc0, free-st, st, ed.  |
| `animated` | boolean |  | Animated.  |
| `categories` | array |  | Category slugs from list_filters, e.g. furniture-home.  |
| `downloadable` | boolean |  | true: only models the author allows to download.  |
| `staff_picked` | boolean |  | Staff picked.  |
| `max_face_count` | number |  | Maximum polygon (face) count, e.g. 50000 for low poly.  |
| `min_face_count` | number |  | Minimum polygon (face) count.  |

## Details

The Sketchfab Search Models API searches 3D models across Sketchfab using text queries, category and tag slugs, face counts, and licensing filters. It can also parse search and tag URLs directly from sketchfab.com to extract query filters. The response returns model metadata including polygon counts, ready-to-use attribution lines, creator profiles, format byte sizes, and thumbnail image links.

### Use cases

- Find downloadable Creative Commons 3D assets meeting a strict polygon count limit for real-time engines.
- Retrieve preformatted license attribution text to programmatically credit 3D model creators in an application.
- Query models created by a specific user profile or tagged with specific keywords like lowpoly.
- Parse existing Sketchfab category or search URLs to extract matching 3D asset metadata.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sketchfab/search-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"count": 5, "downloadable": true, "query": "chair"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `animated` | boolean | No | Animated. |
| `categories` | array<string> | No | Category slugs from list_filters, e.g. furniture-home. |
| `count` | number | No | Results per page, default 24. |
| `cursor` | string | No | next_cursor of the previous page. |
| `downloadable` | boolean | No | true: only models the author allows to download. |
| `license` | string | No | One licence slug: by (CC BY), by-sa, by-nd, by-nc, by-nc-sa, by-nc-nd, cc0, free-st, st, ed. |
| `max_face_count` | number | No | Maximum polygon (face) count, e.g. 50000 for low poly. |
| `min_face_count` | number | No | Minimum polygon (face) count. |
| `query` | string | No | Free text, e.g. chair. |
| `sort` | string | No | Default relevance. |
| `staff_picked` | boolean | No | Staff picked. |
| `tags` | array<string> | No | Tag slugs, e.g. ["lowpoly"]. |
| `url` | string | No | A sketchfab.com/search?q=..., /tags/{tag} or /3d-models/categories/{slug} URL; explicit inputs override its filters. |
| `user` | string | No | Only models by this username. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "next_cursor": "5",
  "notice": "Metadata from the Sketchfab Data API. Model archives can only be downloaded by a signed-in Sketchfab user (OAuth Download API), so no download URL is returne...",
  "observed_at_ms": 1798333200150,
  "results": [
    {
      "animation_count": 0,
      "attribution": "\"The Wizard's Chair\" (https://sketchfab.com/3d-models/9aea3b516d3e4e169710049b32282670) by SilkevdSmissen (https://sketchfab.com/SilkevdSmissen) is licensed ...",
      "author": {
        "display_name": "SilkevdSmissen",
        "profile_url": "https://sketchfab.com/SilkevdSmissen",
        "uid": "5a7cfd6e11d3497199e8bc4e66a0d7cb",
        "username": "SilkevdSmissen"
      },
      "categories": [
        "art-abstract"
      ],
      "comment_count": 15,
      "embed_url": "https://sketchfab.com/models/9aea3b516d3e4e169710049b32282670/embed",
      "face_count": 999786,
      "formats": [
        {
          "face_count": 999786,
          "format": "glb",
          "size_bytes": 34741352,
          "texture_count": 0,
          "texture_max_resolution": 0,
          "vertex_count": 567902
        }
      ],
      "is_age_restricted": false,
      "is_downloadable": true,
      "license": {
        "attribution_required": true,
        "commercial_use_allowed": false,
        "full_name": "CC Attribution-NonCommercial-NoDerivs",
        "label": "CC Attribution-NonCommercial-NoDerivs",
        "requirements": "Author must be credited. No commercial use. Modified versions can not be distributed.",
        "slug": "by-nc-nd",
        "uid": "34b725081a6a4184957efaec2cb84ed3",
        "url": "http://creativecommons.org/licenses/by-nc-nd/4.0/"
      },
      "like_count": 477,
      "name": "The Wizard's Chair",
      "page_url": "https://sketchfab.com/3d-models/9aea3b516d3e4e169710049b32282670",
      "published_at": "2020-11-03T13:58:21.718675",
      "staff_picked": true,
      "tags": [
        "dae"
      ],
      "thumbnail": {
        "height": 576,
        "url": "https://media.sketchfab.com/models/9aea3b516d3e4e169710049b32282670/thumbnails/0d1323875aea4916af4533b6c634b720/33496399439944519081eedd1632b0fd.jpeg",
        "width": 1024
      },
      "uid": "9aea3b516d3e4e169710049b32282670",
      "vertex_count": 499991,
      "view_count": 12303
    }
  ],
  "source_url": "https://api.sketchfab.com/v3/search?type=models&q=chair&downloadable=true&count=5"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of model results returned in the current response page. |
| `next_cursor` | A string token used as the cursor query parameter to retrieve the next page of results. |
| `results[].uid` | The unique identifier string of the Sketchfab 3D model. |
| `results[].attribution` | A preformatted attribution string containing the model title, author, and license terms. |
| `results[].face_count` | The total polygon or face count of the base 3D model. |
| `results[].formats[].format` | The archive format type available for the model, such as glb, gltf, or usdz. |
| `results[].formats[].size_bytes` | The uncompressed archive file size for the specified format in bytes. |
| `results[].license.slug` | The machine-readable license identifier, such as by, by-nc, or cc0. |
| `results[].thumbnail.url` | The public URL to the generated thumbnail preview image. |
| `results[].embed_url` | The Sketchfab viewer iframe embed URL for direct playback. |

### Notes

- Pagination is handled via next_cursor, which should be passed into the cursor parameter on subsequent requests; default page size is 24 items.
- Passing an explicit sketchfab.com URL into the url parameter auto-populates query filters, but explicit body parameters override values found in the URL.
- Actual model file archives require authenticated user downloads, so direct download download URLs are not provided in this search endpoint; use [sketchfab/get-model](get-model.md) to inspect specific asset details.
- Data comes from Sketchfab and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sketchfab/search-models.json`](../../../catalog/models/sketchfab/search-models.json) · Store page: https://www.sandbase.ai/model/sketchfab/search-models
