# OpenGameArt.org Asset Search API: pricing, parameters and code examples

`opengameart/search-art` · data API · OpenGameArt.org · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/opengameart-org.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=opengameart%2Fsearch-art#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to discover assets.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=opengameart%2Fsearch-art#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=opengameart%2Fsearch-art#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "opengameart/search-art"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('opengameart/search-art', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("opengameart/search-art", {});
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
	result, err := c.Run(ctx, "opengameart/search-art", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/opengameart/search-art` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 0-based page index; use next_page from the previous call.  |
| `sort` | string |  | Sort.  |
| `tags` | array |  | Exact tag names (see suggest_tags), combined with tags_op.  |
| `query` | string |  | Free-text keywords matched against the site's search index (title, description, tags).  |
| `title` | string |  | Substring the asset title must contain.  |
| `author` | string |  | Author username exactly as in /users/{username}.  |
| `tags_op` | string |  | How the tags combine: any of them, all of them, or none of them.  |
| `licenses` | array |  | Any of the selected licenses must apply to the asset.  |
| `per_page` | number |  | Page size; only these values are accepted by the site.  |
| `art_types` | array |  | Art types.  |

## Details

Searches game assets on OpenGameArt.org using free-text queries, exact tags, art categories, licenses, and author filters. Returns a paginated list of asset previews containing titles, slugs, thumbnails, and destination URLs alongside total result counts. All parameters are optional, allowing broad catalog browsing or targeted discovery.

### Use cases

- Search for 2D sprite sheets released under the CC0 license.
- Find music and sound effects created by a specific author username.
- Look up game assets matching exact tags suggested via the tag discovery endpoint.
- Discover newly uploaded or popular 3D models sorted by relevance or favorites.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/opengameart/search-art" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `art_types` | array<string> | No | Art types. |
| `author` | string | No | Author username exactly as in /users/{username}. |
| `licenses` | array<string> | No | Any of the selected licenses must apply to the asset. |
| `page` | number | No | 0-based page index; use next_page from the previous call. |
| `per_page` | number | No | Page size; only these values are accepted by the site. |
| `query` | string | No | Free-text keywords matched against the site's search index (title, description, tags). |
| `sort` | string | No | Sort. |
| `tags` | array<string> | No | Exact tag names (see suggest_tags), combined with tags_op. |
| `tags_op` | string | No | How the tags combine: any of them, all of them, or none of them. |
| `title` | string | No | Substring the asset title must contain. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "slug": "trevor-martial-artist",
      "thumbnail_url": "https://opengameart.org/sites/default/files/styles/thumbnail/public/trev-bb_0.png.preview.jpg",
      "title": "Trevor - Martial Artist",
      "url": "https://opengameart.org/content/trevor-martial-artist"
    }
  ],
  "next_page": 1,
  "observed_at_ms": 1798475620652,
  "page": 0,
  "per_page": 24,
  "source_url": "https://opengameart.org/art-search-advanced?keys=&title=&field_art_tags_tid_op=or&field_art_tags_tid=&name=&sort_by=score&sort_order=DESC&items_per_page=24",
  "total": 36383
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items` | List of asset preview objects matching the search criteria. |
| `items[].title` | The public display title of the asset. |
| `items[].slug` | URL-safe identifier for the asset, used to retrieve full details via the get-art API. |
| `items[].thumbnail_url` | Direct HTTPS link to the preview image for the asset. |
| `items[].url` | Canonical web page URL for the asset on OpenGameArt.org. |
| `page` | Zero-based index of the current page. |
| `next_page` | Zero-based index to supply in the next request to fetch the subsequent page. |
| `per_page` | Number of asset results requested per page. |
| `total` | Total count of assets matching the query across all pages. |
| `observed_at_ms` | Timestamp of the search execution in Unix milliseconds. |

### Notes

- Pagination is zero-based; pass the value returned in `next_page` to the `page` parameter of the next request.
- Tag names must be exact strings; use [suggest-tags](suggest-tags.md) to look up valid values before searching with `tags` and `tags_op`.
- To retrieve complete file downloads, licensing details, and descriptions, pass `items[].slug` to [get-art](get-art.md).
- Data comes from OpenGameArt.org and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/opengameart/search-art.json`](../../../catalog/models/opengameart/search-art.json) · Store page: https://www.sandbase.ai/model/opengameart/search-art
