# Cleveland Museum of Art Open Access Search Artworks API: pricing, parameters and code examples

`clevelandart/search-artworks` · data API · Cleveland Museum of Art Open Access · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cleveland-museum-of-art-open-access.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=clevelandart%2Fsearch-artworks#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discover artworks by an artist, period, medium, or department, then call get_artwork with an ID for full provenance, tombstone, and high-res image URLs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=clevelandart%2Fsearch-artworks#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=clevelandart%2Fsearch-artworks#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "clevelandart/search-artworks"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('clevelandart/search-artworks', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("clevelandart/search-artworks", {});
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
	result, err := c.Run(ctx, "clevelandart/search-artworks", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/clevelandart/search-artworks` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Full-text search query, e.g. monet or landscape.  |
| `cc0` | boolean |  | When true, restrict to CC0 public-domain artworks.  |
| `skip` | number |  | Skip.  |
| `limit` | number |  | Limit.  |
| `artists` | string |  | Filter by artist name.  |
| `has_image` | boolean |  | When true, restrict to artworks with digital images.  |
| `department` | string |  | Filter by museum department.  |
| `artwork_type` | string |  | Filter by artwork type, e.g. Painting, Sculpture.  |
| `continuation` | string |  | Continuation.  |

## Details

This API searches the Cleveland Museum of Art collection and returns a list of matching artwork records with metadata, display locations, and image URLs. It accepts optional search queries and filters including artist name, department, medium type, public domain status, and image availability.

### Use cases

- Locate collection pieces by an artist to obtain IDs for detailed lookup with [clevelandart/get-artwork](get-artwork.md).
- Filter museum holdings by department or artwork type to populate category browsing interfaces.
- Retrieve public-domain artworks by setting the CC0 flag for open-access image reuse.
- Execute full-text searches against titles and descriptions to find artworks matching specific keywords.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/clevelandart/search-artworks" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `artists` | string | No | Filter by artist name. |
| `artwork_type` | string | No | Filter by artwork type, e.g. Painting, Sculpture. |
| `cc0` | boolean | No | When true, restrict to CC0 public-domain artworks. |
| `continuation` | string | No | Continuation. |
| `department` | string | No | Filter by museum department. |
| `has_image` | boolean | No | When true, restrict to artworks with digital images. |
| `limit` | number | No | Limit. |
| `q` | string | No | Full-text search query, e.g. monet or landscape. |
| `skip` | number | No | Skip. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "accession_number": "1915.534",
      "artwork_type": "Painting",
      "creation_date": "c. 1765",
      "creators": [
        "John Singleton Copley (American, born the thirteen colonies, 1738–1815)"
      ],
      "culture": [
        "United States"
      ],
      "current_location": "204 Colonial American",
      "department": "American Painting and Sculpture",
      "id": 94979,
      "share_license_status": "CC0",
      "technique": "oil on canvas",
      "title": "Nathaniel Hurd",
      "url": "https://clevelandart.org/art/1915.534",
      "web_image_url": "https://openaccess-cdn.clevelandart.org/1915.534/1915.534_web.jpg"
    }
  ],
  "limit": 10,
  "skip": 0,
  "source_url": "https://openaccess-api.clevelandart.org/api/artworks/?limit=10&skip=0",
  "total": 68828
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].id` | Unique integer identifier for the artwork record. |
| `items[].accession_number` | Museum accession number assigned to the object, formatted as a string. |
| `items[].title` | Title or object name of the artwork. |
| `items[].creators[]` | List of strings detailing the artist or maker names, nationalities, and birth/death dates. |
| `items[].creation_date` | Estimated or exact date range when the artwork was made. |
| `items[].department` | Name of the curatorial department managing the artwork. |
| `items[].share_license_status` | Copyright or open-access licensing tier, such as 'CC0'. |
| `items[].web_image_url` | Direct URL to a web-optimized JPEG image of the artwork. |
| `total` | Total number of artworks matching the search parameters across the full collection. |

### Notes

- Pagination is controlled using the `limit` parameter to specify page size and `skip` to offset results.
- Boolean parameters `cc0` and `has_image` filter results exclusively to open-access works or records with digital media.
- Use the integer `id` from any result item to query [clevelandart/get-artwork](get-artwork.md) for full provenance, tombstone text, and high-resolution assets.
- Data comes from Cleveland Museum of Art Open Access and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/clevelandart/search-artworks.json`](../../../catalog/models/clevelandart/search-artworks.json) · Store page: https://www.sandbase.ai/model/clevelandart/search-artworks
