# Unsplash Photo Details API: pricing, parameters and code examples

`unsplash/get-photo` · data API · Unsplash · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/unsplash.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=unsplash%2Fget-photo#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Reading a pasted https://unsplash.com/photos/{slug} URL, or details for a photo id from search_photos.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=unsplash%2Fget-photo#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=unsplash%2Fget-photo#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "unsplash/get-photo", "photo": "Ekfr1mRpo1w"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('unsplash/get-photo', {'photo': 'Ekfr1mRpo1w'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("unsplash/get-photo", {
  "photo": "Ekfr1mRpo1w"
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
	result, err := c.Run(ctx, "unsplash/get-photo", sandbase.Params{
		"photo": "Ekfr1mRpo1w",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/unsplash/get-photo` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `photo` | string | yes | Photo id (kqguzgvYrtM), slug, or https://unsplash.com/photos/{slug} URL.  |

## Details

This API retrieves metadata for an individual Unsplash photo, including image URLs, licensing, creator details, EXIF data, and engagement metrics. It requires a single photo parameter provided as an ID, a slug, or a full Unsplash photo page URL.

### Use cases

- Parse a pasted Unsplash URL to retrieve direct image links and photographer credit.
- Fetch technical EXIF data such as camera model, focal length, and exposure settings for photography displays.
- Retrieve download page links and resolution dimensions for image processing pipelines.
- Display license terms and author portfolio URLs for attribution compliance.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/unsplash/get-photo" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"photo": "Ekfr1mRpo1w"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `photo` | string | Yes | Photo id (kqguzgvYrtM), slug, or https://unsplash.com/photos/{slug} URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "alt_description": "Ripples of sand dunes in the desert",
  "alternative_slugs": {
    "de": "wellen-von-sanddunen-in-der-wuste-Ekfr1mRpo1w",
    "en": "ripples-of-sand-dunes-in-the-desert-Ekfr1mRpo1w",
    "es": "ondas-de-dunas-de-arena-en-el-desierto-Ekfr1mRpo1w",
    "fr": "des-ondulations-de-dunes-de-sable-dans-le-desert-Ekfr1mRpo1w",
    "id": "riak-bukit-pasir-di-padang-pasir-Ekfr1mRpo1w",
    "it": "increspature-di-dune-di-sabbia-nel-deserto-Ekfr1mRpo1w",
    "ja": "砂漠の砂丘のさざ波-Ekfr1mRpo1w",
    "ko": "사막의-모래언덕-물결-Ekfr1mRpo1w",
    "pt": "ondulacoes-de-dunas-de-areia-no-deserto-Ekfr1mRpo1w"
  },
  "asset_type": "photo",
  "blur_hash": "L5ExOl^PaebH~9oeazj@xZsmjZWV",
  "color": "#735940",
  "created_at": "2025-12-22T14:57:43Z",
  "description": "Close-up of wind-shaped sand ripples, illuminated by warm light that softly defines texture and shadow.",
  "download_page": "https://unsplash.com/photos/Ekfr1mRpo1w/download",
  "downloads": 24852,
  "exif": {
    "aperture": "6.3",
    "exposure_time": "1/800",
    "focal_length": "140.0",
    "iso": 200,
    "make": "Canon",
    "model": " EOS RP",
    "name": "Canon, EOS RP"
  },
  "height": 4160,
  "id": "Ekfr1mRpo1w",
  "license": {
    "name": "Unsplash License",
    "url": "https://unsplash.com/license"
  },
  "likes": 45,
  "location": {
    "city": null,
    "country": null,
    "latitude": 0,
    "longitude": 0,
    "name": null
  },
  "observed_at_ms": 1798333052715,
  "plus": false,
  "premium": false,
  "promoted_at": "2025-12-27T00:17:00Z",
  "public_domain": false,
  "slug": "ripples-of-sand-dunes-in-the-desert-Ekfr1mRpo1w",
  "sponsorship": null,
  "tags": [
    "texture"
  ],
  "topics": [
    {
      "id": "6sMVjTLSkeQ",
      "slug": "nature",
      "title": "Nature"
    }
  ],
  "updated_at": "2026-12-26T16:11:22Z",
  "url": "https://unsplash.com/photos/ripples-of-sand-dunes-in-the-desert-Ekfr1mRpo1w",
  "urls": {
    "full": "https://images.unsplash.com/photo-1766414803516-bb96b911b7de?crop=entropy&cs=srgb&fm=jpg&ixlib=rb-4.1.0&q=85",
    "raw": "https://images.unsplash.com/photo-1766414803516-bb96b911b7de?ixlib=rb-4.1.0",
    "regular": "https://images.unsplash.com/photo-1766414803516-bb96b911b7de?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixlib=rb-4.1.0&q=80&w=1080",
    "small": "https://images.unsplash.com/photo-1766414803516-bb96b911b7de?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixlib=rb-4.1.0&q=80&w=400"
  },
  "user": {
    "for_hire": false,
    "id": "OsJu2w68Pl0",
    "name": "Pedro Kümmel",
    "portfolio_url": "http://www.pedrokummel.com.br",
    "total_photos": 28,
    "url": "https://unsplash.com/@pedrokummel",
    "username": "pedrokummel"
  },
  "views": 1223757,
  "width": 6240
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique string identifier for the photo. |
| `description` | User-supplied text description of the photo content. |
| `urls.raw` | Direct URL to the original, uncropped image file without format constraints. |
| `download_page` | URL pointing to the photo's web download page. |
| `exif.make` | Camera manufacturer name extracted from the photo metadata. |
| `license.name` | Name of the license governing the image's use. |
| `user.username` | Unsplash username of the photographer who uploaded the image. |
| `views` | Total count of times the photo has been viewed on Unsplash. |
| `downloads` | Total count of times the photo has been downloaded. |
| `topics[].title` | Display title of an Unsplash topic category associated with the photo. |

### Notes

- The photo input accepts a raw alphanumeric ID, a full slug, or a complete URL matching https://unsplash.com/photos/{slug}.
- Direct image files can be accessed via urls.raw or download_page, but this endpoint does not execute or resolve Unsplash's tracked download redirects.
- To find visually or contextually similar images for a returned photo ID, query [unsplash/related-photos](related-photos.md).
- Profile and upload counts for the photographer returned in user can be expanded using [unsplash/get-user](get-user.md).
- Data comes from Unsplash and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/unsplash/get-photo.json`](../../../catalog/models/unsplash/get-photo.json) · Store page: https://www.sandbase.ai/model/unsplash/get-photo
