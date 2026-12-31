# gob.mx Photo Gallery Details API: pricing, parameters and code examples

`gob-mx/get-gallery` · data API · gob.mx · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gob-mx.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gob-mx%2Fget-gallery#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pass the `agency` and `slug` of a card from list_archive with section galerias, for example official photographs of a road construction project.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gob-mx%2Fget-gallery#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gob-mx%2Fget-gallery#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gob-mx/get-gallery", "agency": "sict", "slug": "rampas-de-emergencia-reducen-riesgos-en-carreteras-federales-435796"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gob-mx/get-gallery', {'agency': 'sict', 'slug': 'rampas-de-emergencia-reducen-riesgos-en-carreteras-federales-435796'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gob-mx/get-gallery", {
  "agency": "sict",
  "slug": "rampas-de-emergencia-reducen-riesgos-en-carreteras-federales-435796"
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
	result, err := c.Run(ctx, "gob-mx/get-gallery", sandbase.Params{
		"agency": "sict",
		"slug": "rampas-de-emergencia-reducen-riesgos-en-carreteras-federales-435796",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gob-mx/get-gallery` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `slug` | string | yes | Gallery slug from the card URL (/<agency>/galerias/<slug>); usually ends in the gallery number. Pattern: ^[A-Za-z0-9][A-Za-z0-9_.-]*$.  |
| `agency` | string | yes | Pattern: ^[a-z0-9][a-z0-9_-]*$.  |

## Details

The gob.mx Get Gallery API retrieves full details and media URLs for a specific agency photo gallery published on the Mexican government portal. It requires the agency identifier and the gallery slug found in the gallery's URL. The response includes gallery metadata, cover image, and the complete ordered list of high-resolution images.

### Use cases

- Downloading high-resolution official photographs from public infrastructure or government project galleries.
- Archiving multimedia content associated with specific Mexican government agencies.
- Displaying official government photo carousels in external news feeds or reporting tools.
- Extracting metadata and publication dates for media monitoring and tracking agency visual campaigns.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gob-mx/get-gallery" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"agency": "sict", "slug": "rampas-de-emergencia-reducen-riesgos-en-carreteras-federales-435796"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agency` | string | Yes | Pattern: ^[a-z0-9][a-z0-9_-]*$. |
| `slug` | string | Yes | Gallery slug from the card URL (/<agency>/galerias/<slug>); usually ends in the gallery number. Pattern: ^[A-Za-z0-9][A-Za-z0-9_.-]*$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agency": "sict",
  "cover_image_url": "https://www.gob.mx/cms/uploads/gallery/main_image/77176/WhatsApp_Image_2026-09-15_at_09.40.56.jpeg",
  "gallery_id": "77176",
  "image_count": 6,
  "images": [
    {
      "image_id": "1102887",
      "index": 0,
      "url": "https://www.gob.mx/cms/uploads/image/file/1102887/WhatsApp_Image_2026-09-15_at_09.40.58.jpeg"
    }
  ],
  "observed_at_ms": 1798476725508,
  "published_date": "2026-09-15",
  "slug": "rampas-de-emergencia-reducen-riesgos-en-carreteras-federales-435796",
  "title": "Rampas de emergencia reducen riesgos en Carreteras Federales",
  "url": "https://www.gob.mx/sict/galerias/rampas-de-emergencia-reducen-riesgos-en-carreteras-federales-435796"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `agency` | Short text identifier for the publishing agency, such as 'sict'. |
| `cover_image_url` | Direct URL pointing to the featured main cover image of the gallery. |
| `gallery_id` | Unique numeric identifier assigned to the gallery, returned as a string. |
| `image_count` | Total number of images contained within the gallery. |
| `images[].image_id` | Unique numeric identifier assigned to an individual photo file, returned as a string. |
| `images[].index` | Zero-based position indicating the sequence order of the image in the gallery carousel. |
| `images[].url` | Direct URL pointing to the original full-size image file. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the gallery data was fetched. |
| `published_date` | Publication date of the gallery formatted as YYYY-MM-DD. |
| `title` | Official headline or title of the photo gallery. |

### Notes

- The required `slug` parameter typically ends in a numeric ID and can be obtained by querying the [gob-mx/list-archive](list-archive.md) endpoint with the section set to `galerias`.
- Both `agency` (matching `^[a-z0-9][a-z0-9_-]*$`) and `slug` (matching `^[A-Za-z0-9][A-Za-z0-9_.-]*$`) are required string parameters.
- Image items in the `images` array are ordered sequentially according to the `index` field.
- Data comes from gob.mx and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gob-mx/get-gallery.json`](../../../catalog/models/gob-mx/get-gallery.json) · Store page: https://www.sandbase.ai/model/gob-mx/get-gallery
