# Curated Site Details API: pricing, parameters and code examples

`curated-design/get-site` · data API · Curated · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/curated.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=curated-design%2Fget-site#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After list_sites, list_shelf_sites or search_sites returned an id, or when the user pastes a curated.design/sites/s/ URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=curated-design%2Fget-site#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=curated-design%2Fget-site#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "curated-design/get-site", "id": 44841}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('curated-design/get-site', {'id': 44841})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("curated-design/get-site", {
  "id": 44841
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
	result, err := c.Run(ctx, "curated-design/get-site", sandbase.Params{
		"id": 44841,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/curated-design/get-site` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | number |  | Curated site id, e.g. 44841.  |
| `url` | string |  | Alternative to `id`: the detail page URL. Pattern: ^https?://(www\.)?curated\.design/sites/s/[0-9]+/?(\?.*)?$.  |

## Details

This API retrieves complete metadata for a single design showcase site featured on curated.design. It accepts either a numeric site ID or the full detail page URL. The returned payload includes site descriptions, media assets, taxonomy tags, and related recommendations.

### Use cases

- Fetch preview media and external URLs after finding site IDs via [curated-design/search-sites](search-sites.md).
- Display design agency profiles, style classifications, and video previews in an internal inspiration board.
- Resolve user-submitted curated.design links into structured data containing industry categories and tags.
- Discover similar web design references using the curated related sites list.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/curated-design/get-site" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": 44841}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | number | No | Curated site id, e.g. 44841. |
| `url` | string | No | Alternative to `id`: the detail page URL. Pattern: ^https?://(www\.)?curated\.design/sites/s/[0-9]+/?(\?.*)?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": {
    "name": "Agency",
    "slug": "agency"
  },
  "description": "A digital design and development studio creating high-performance websites, brands and interactive experiences.",
  "detail_url": "https://curated.design/sites/s/44841/",
  "id": 44841,
  "image": "https://curated-images.b-cdn.net/objects/900e157cf0a0a59fe9870dcb41d205403c37681edf0b2b7032c76ec5a7352c88/52ac7aad0c029c83a0fde769716ba3a93c3db0deb28f0d37771...",
  "observed_at_ms": 1798478186544,
  "related": [
    {
      "detail_url": "https://curated.design/sites/s/331893/",
      "id": 331893,
      "thumbnail": "https://craftwork-files.b-cdn.net/bunny-s3-v2/previews/88bcabb3-18bc-4351-90f7-854ec69e7383/www.deadwater.fr_.png?width=800",
      "title": "Deadwater",
      "url": "https://www.deadwater.fr/"
    }
  ],
  "source_url": "https://curated.design/sites/s/44841/",
  "styles": [
    {
      "name": "Neobrutalism",
      "slug": "neobrutalism"
    }
  ],
  "tags": [
    {
      "name": "digital experiences",
      "slug": "digital-experiences"
    }
  ],
  "title": "Basement Studio",
  "url": "https://basement.studio/",
  "video": "https://curated-video.b-cdn.net/objects/6451a059c36817f93b6c139ebd73f17ac784e53b994672344a6fb75930b77b69/c7bda1afe71fafe70c450aa0b966c674c7b7081885ea5ec49377..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique numeric identifier of the site on curated.design. |
| `title` | The name of the featured website or studio. |
| `url` | The live destination URL of the featured website. |
| `description` | The editorial summary describing the website's focus and features. |
| `image` | Direct URL to the high-resolution static preview image hosted on a CDN. |
| `video` | Direct URL to the screen recording video preview of the website. |
| `category.slug` | Machine-readable identifier for the primary industry category, such as 'agency'. |
| `styles[].slug` | URL-friendly slugs representing the visual design styles applied to the site. |
| `tags[].name` | Display labels for descriptive tags associated with the entry. |
| `related[].id` | Numeric identifier of a related design showcase site. |

### Notes

- Requests require either `id` as a number or `url` matching the pattern `^https?://(www\.)?curated\.design/sites/s/[0-9]+/?(\?.*)?$`.
- If the provided `id` does not match an existing showcase entry, the API returns a not found status.
- You can obtain valid site identifiers using [curated-design/list-sites](list-sites.md) or [curated-design/list-shelf-sites](list-shelf-sites.md).
- Data comes from Curated and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/curated-design/get-site.json`](../../../catalog/models/curated-design/get-site.json) · Store page: https://www.sandbase.ai/model/curated-design/get-site
