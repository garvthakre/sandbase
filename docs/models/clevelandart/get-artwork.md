# Cleveland Museum of Art Open Access Get Artwork API: pricing, parameters and code examples

`clevelandart/get-artwork` · data API · Cleveland Museum of Art Open Access · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cleveland-museum-of-art-open-access.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=clevelandart%2Fget-artwork#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Retrieve full metadata and image URLs for a specific artwork ID.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=clevelandart%2Fget-artwork#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=clevelandart%2Fget-artwork#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "clevelandart/get-artwork", "id": 94979}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('clevelandart/get-artwork', {'id': 94979})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("clevelandart/get-artwork", {
  "id": 94979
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
	result, err := c.Run(ctx, "clevelandart/get-artwork", sandbase.Params{
		"id": 94979,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/clevelandart/get-artwork` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | number |  | Numeric artwork ID, e.g. 135382.  |
| `url` | string |  | An openaccess-api.clevelandart.org/api/artworks/<id> URL.  |

## Details

This API retrieves detailed metadata and image URLs for a single artwork from the Cleveland Museum of Art collection. It requires either a numeric artwork ID or a direct API URL for the object.

### Use cases

- Displaying full object records and downloadable images on an art history reference site.
- Checking CC0 licensing status to confirm if an image can be reused publicly.
- Importing physical dimensions, medium techniques, and gallery locations into collections management software.
- Fetching creator biographical details and date ranges for exhibition labeling.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/clevelandart/get-artwork" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": 94979}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | number | No | Numeric artwork ID, e.g. 135382. |
| `url` | string | No | An openaccess-api.clevelandart.org/api/artworks/<id> URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "accession_number": "1915.534",
  "artwork_type": "Painting",
  "collection": "American - Painting",
  "creation_date": "c. 1765",
  "creation_date_earliest": 1760,
  "creation_date_latest": 1770,
  "creators": [
    {
      "birth_year": "1738",
      "death_year": "1815",
      "description": "John Singleton Copley (American, born the thirteen colonies, 1738–1815)",
      "role": "artist"
    }
  ],
  "creditline": "Gift of the John Huntington Art and Polytechnic Trust",
  "culture": [
    "United States"
  ],
  "current_location": "204 Colonial American",
  "department": "American Painting and Sculpture",
  "description": "Hurd was a prominent silversmith and engraver in Boston, and the warm gaze and unforced smile in his portrait by Copley suggest the friendship between the tw...",
  "full_image_url": "https://openaccess-cdn.clevelandart.org/1915.534/1915.534_full.tif",
  "id": 94979,
  "measurements": "Framed: 90.5 x 78 x 6.5 cm (35 5/8 x 30 11/16 x 2 9/16 in.); Unframed: 76.2 x 64.8 cm (30 x 25 1/2 in.)",
  "print_image_url": "https://openaccess-cdn.clevelandart.org/1915.534/1915.534_print.jpg",
  "share_license_status": "CC0",
  "source_url": "https://openaccess-api.clevelandart.org/api/artworks/94979",
  "technique": "oil on canvas",
  "title": "Nathaniel Hurd",
  "title_in_original_language": null,
  "tombstone": "Nathaniel Hurd, c. 1765. John Singleton Copley (American, born the thirteen colonies, 1738–1815). Oil on canvas; framed: 90.5 x 78 x 6.5 cm (35 5/8 x 30 11/1...",
  "url": "https://clevelandart.org/art/1915.534",
  "web_image_url": "https://openaccess-cdn.clevelandart.org/1915.534/1915.534_web.jpg"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique numeric identifier for the artwork record. |
| `title` | Display title of the artwork. |
| `creators[].description` | Summary text containing the creator's name, nationality, and birth and death years. |
| `creators[].role` | Role of the person in relation to the work, such as artist. |
| `creation_date` | Approximate or exact creation date represented as text. |
| `measurements` | Physical dimensions of the artwork, given in centimeters and inches for framed and unframed states. |
| `current_location` | Museum gallery number and room name where the item is currently on view. |
| `share_license_status` | License designation for the object and its digital assets, such as CC0. |
| `web_image_url` | Direct URL to a web-optimized JPEG image hosted on the museum's CDN. |
| `full_image_url` | Direct URL to the full-resolution TIFF master image file. |

### Notes

- Requests accept either the numeric 'id' parameter or the full 'url' endpoint path pointing to the artwork.
- To look up valid artwork IDs by keyword, title, or department, use [clevelandart/search-artworks](search-artworks.md).
- Fields such as 'title_in_original_language' or image URLs may return null if no translation or public image is available.
- Data comes from Cleveland Museum of Art Open Access and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/clevelandart/get-artwork.json`](../../../catalog/models/clevelandart/get-artwork.json) · Store page: https://www.sandbase.ai/model/clevelandart/get-artwork
