# Unsplash Collection Details API: pricing, parameters and code examples

`unsplash/get-collection` · data API · Unsplash · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/unsplash.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=unsplash%2Fget-collection#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Reading a pasted https://unsplash.com/collections/{id}/{slug} URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=unsplash%2Fget-collection#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=unsplash%2Fget-collection#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "unsplash/get-collection", "collection": "9014323"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('unsplash/get-collection', {'collection': '9014323'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("unsplash/get-collection", {
  "collection": "9014323"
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
	result, err := c.Run(ctx, "unsplash/get-collection", sandbase.Params{
		"collection": "9014323",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/unsplash/get-collection` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `collection` | string | yes | Collection id (mQvi-RenECQ, 9014323) or https://unsplash.com/collections/{id}/{slug} URL.  |

## Details

Returns metadata for a single Unsplash collection, including its title, description, curator profile, photo count, and cover photo. It accepts either an Unsplash collection ID or a complete collection URL as input.

### Use cases

- Parsing metadata and preview images from user-submitted Unsplash collection URLs.
- Displaying collection summary cards with cover photos and curator attribution.
- Monitoring photo counts and update timestamps across curated photography collections.
- Extracting cover image source URLs and dimensions for responsive layout rendering.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/unsplash/get-collection" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"collection": "9014323"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `collection` | string | Yes | Collection id (mQvi-RenECQ, 9014323) or https://unsplash.com/collections/{id}/{slug} URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cover_photo": {
    "alt_description": "Abstract fluid art with swirling turquoise and dark grey paint patterns",
    "asset_type": "photo",
    "color": "#26c0c0",
    "created_at": "2026-11-13T07:41:34Z",
    "description": null,
    "download_page": "https://unsplash.com/photos/4Gy3I6tHZ9g/download",
    "height": 4000,
    "id": "4Gy3I6tHZ9g",
    "license": {
      "name": "Unsplash License",
      "url": "https://unsplash.com/license"
    },
    "likes": 3,
    "plus": false,
    "premium": false,
    "promoted_at": "2026-12-16T00:17:00Z",
    "sponsorship": null,
    "url": "https://unsplash.com/photos/swirling-turquoise-and-grey-fluid-art-4Gy3I6tHZ9g",
    "urls": {
      "full": "https://images.unsplash.com/photo-1794555548189-7bf5fc323715?ixlib=rb-4.1.0&q=85&fm=jpg&crop=entropy&cs=srgb",
      "raw": "https://images.unsplash.com/photo-1794555548189-7bf5fc323715?ixlib=rb-4.1.0",
      "regular": "https://images.unsplash.com/photo-1794555548189-7bf5fc323715?ixlib=rb-4.1.0&q=80&fm=jpg&crop=entropy&cs=tinysrgb&w=1080&fit=max",
      "small": "https://images.unsplash.com/photo-1794555548189-7bf5fc323715?ixlib=rb-4.1.0&q=80&fm=jpg&crop=entropy&cs=tinysrgb&w=400&fit=max"
    },
    "user": {
      "for_hire": false,
      "id": "ogQykx6hk_c",
      "name": "Pawel Czerwinski",
      "portfolio_url": null,
      "total_photos": 2744,
      "url": "https://unsplash.com/@pawel_czerwinski",
      "username": "pawel_czerwinski"
    },
    "width": 6000
  },
  "description": null,
  "featured": true,
  "id": "9014323",
  "last_collected_at": "2026-12-17T13:56:41Z",
  "observed_at_ms": 1798333053190,
  "private": false,
  "published_at": "2026-08-24T07:56:09Z",
  "title": "abstract / electric",
  "total_photos": 923,
  "total_plus": 1,
  "updated_at": "2026-12-17T13:56:41Z",
  "url": "https://unsplash.com/collections/9014323/abstract-electric",
  "user": {
    "for_hire": true,
    "id": "WLm7CCddIo8",
    "name": "dan thorn",
    "portfolio_url": null,
    "total_photos": 0,
    "url": "https://unsplash.com/@danth45",
    "username": "danth45"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique string identifier of the collection. |
| `title` | Display title of the collection. |
| `total_photos` | Total count of photos currently in the collection. |
| `user.username` | Unsplash username of the user who created and curates the collection. |
| `cover_photo.id` | Unique string identifier of the image set as the collection cover photo. |
| `cover_photo.color` | Dominant color of the cover photo expressed as a hex code. |
| `cover_photo.urls.regular` | Direct HTTPS image URL for the cover photo formatted at standard web resolution (1080px width). |
| `cover_photo.user.name` | Full name of the photographer who captured the cover photo. |
| `published_at` | ISO 8601 timestamp indicating when the collection was published. |

### Notes

- Accepts either an ID string (such as `9014323`) or a complete web URL in the format `https://unsplash.com/collections/{id}/{slug}`.
- Only the cover photo is returned; individual member photos within the collection are not included in this response.
- To retrieve complete details for the cover image or other images, use [unsplash/get-photo](get-photo.md).
- To look up the collection curator or cover photographer, use [unsplash/get-user](get-user.md).
- Data comes from Unsplash and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/unsplash/get-collection.json`](../../../catalog/models/unsplash/get-collection.json) · Store page: https://www.sandbase.ai/model/unsplash/get-collection
