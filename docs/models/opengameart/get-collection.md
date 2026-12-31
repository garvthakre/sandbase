# OpenGameArt.org Collection Details API: pricing, parameters and code examples

`opengameart/get-collection` · data API · OpenGameArt.org · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/opengameart-org.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=opengameart%2Fget-collection#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After list_collections, or when get_art reports the collections an asset belongs to.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=opengameart%2Fget-collection#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=opengameart%2Fget-collection#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "opengameart/get-collection", "slug": "epic-fantasy-music"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('opengameart/get-collection', {'slug': 'epic-fantasy-music'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("opengameart/get-collection", {
  "slug": "epic-fantasy-music"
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
	result, err := c.Run(ctx, "opengameart/get-collection", sandbase.Params{
		"slug": "epic-fantasy-music",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/opengameart/get-collection` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `nid` | number |  | Nid.  |
| `url` | string |  | Pattern: ^https?://(www\.)?opengameart\.org/(content\|node)/[^/?#]+.  |
| `slug` | string |  | Pattern: ^[A-Za-z0-9][A-Za-z0-9._~-]*$.  |

## Details

Retrieves the details and contained items of a single OpenGameArt art collection. It accepts a collection identifier via its slug, numerical node ID (nid), or full OpenGameArt URL. The response includes collection metadata, author information, descriptions, favorite counts, and the list of collected assets.

### Use cases

- Displaying the full list of game assets grouped within a curated theme or audio pack.
- Fetching complete collection details using a collection slug found while inspecting an asset via the get-art endpoint.
- Presenting collector profile data, descriptions, and favorite counts on a collection summary page.
- Hydrating asset previews and links for items listed in a collection discovered via the list-collections endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/opengameart/get-collection" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "epic-fantasy-music"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `nid` | number | No | Nid. |
| `slug` | string | No | Pattern: ^[A-Za-z0-9][A-Za-z0-9._~-]*$. |
| `url` | string | No | Pattern: ^https?://(www\.)?opengameart\.org/(content/node)/[^/?#]+. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "author": {
    "url": "https://opengameart.org/users/nehmulos",
    "username": "nehmulos"
  },
  "description_html": "<p>A collection of high quallity music that is apropriate for (medival) fantasy&nbsp;themed games.</p>\n<p>This collection will not contain 8-bit, retro, elec...",
  "description_text": "A collection of high quallity music that is apropriate for (medival) fantasy themed games. This collection will not contain 8-bit, retro, electro music, or m...",
  "favorites_count": 573,
  "items": [
    {
      "slug": "heroic-demise-updated-version",
      "thumbnail_url": "https://opengameart.org/sites/default/files/styles/thumbnail/public/audio_preview/Heroic%20Demise%20%28New%29.mp3.png",
      "title": "Heroic Demise [Updated Version]",
      "url": "https://opengameart.org/content/heroic-demise-updated-version"
    }
  ],
  "nid": 6194,
  "observed_at_ms": 1798478157256,
  "posted_at": "2011-12-01T13:35:00-08:00",
  "slug": "epic-fantasy-music",
  "title": "Epic fantasy music",
  "updated_at": "2014-03-26T12:19:31-07:00",
  "url": "https://opengameart.org/content/epic-fantasy-music"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The title of the collection. |
| `nid` | The unique numerical node identifier of the collection. |
| `slug` | The URL-friendly identifier string for the collection. |
| `author.username` | The username of the user who created the collection. |
| `favorites_count` | Total number of users who have favorited this collection. |
| `description_text` | Plain text description of the collection with HTML formatting stripped. |
| `posted_at` | The creation timestamp of the collection in ISO 8601 format with timezone offset. |
| `items[].title` | The title of an asset contained in the collection. |
| `items[].slug` | The URL slug identifier for an asset in the collection. |
| `items[].thumbnail_url` | The direct image URL for the thumbnail preview of the collected asset. |

### Notes

- Identify the target collection by providing either `slug`, `nid`, or full `url` in the request.
- Asset items returned in `items[]` contain slugs and URLs that can be looked up individually using [opengameart/get-art](get-art.md).
- To find collections to query, use [opengameart/list-collections](list-collections.md) to browse existing collections.
- Data comes from OpenGameArt.org and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/opengameart/get-collection.json`](../../../catalog/models/opengameart/get-collection.json) · Store page: https://www.sandbase.ai/model/opengameart/get-collection
