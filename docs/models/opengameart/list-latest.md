# OpenGameArt.org Recent Uploads API: pricing, parameters and code examples

`opengameart/list-latest` · data API · OpenGameArt.org · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/opengameart-org.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=opengameart%2Flist-latest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To monitor new uploads or browse recent assets without a query.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=opengameart%2Flist-latest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=opengameart%2Flist-latest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "opengameart/list-latest"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('opengameart/list-latest', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("opengameart/list-latest", {});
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
	result, err := c.Run(ctx, "opengameart/list-latest", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/opengameart/list-latest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 0-based page of 10 items.  |

## Details

This API retrieves the newest art submissions published across OpenGameArt.org, returning 10 entries per page. It provides submission metadata including node IDs, titles, author names, tags, licenses, and preview media URLs. Requests accept an optional zero-based page number to navigate through recent items.

### Use cases

- Displaying a live feed of recent game asset uploads in a community dashboard.
- Monitoring newly submitted audio tracks and sprites to notify creators of fresh assets.
- Ingesting the latest community contributions into a local index for offline discovery.
- Tracking recent license adoptions and asset formats used by community contributors.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/opengameart/list-latest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 0-based page of 10 items. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "art_type": "Music",
      "author_name": "Technodono",
      "licenses": [
        "CC0"
      ],
      "nid": 198687,
      "preview_audio_url": "https://opengameart.org/sites/default/files/radiant_sky.mp3",
      "preview_image_url": null,
      "published_at": "2026-12-28T14:02:01Z",
      "slug": "radiant-sky",
      "tags": [
        "bright"
      ],
      "title": "Radiant Sky",
      "url": "https://opengameart.org/content/radiant-sky"
    }
  ],
  "next_page": 1,
  "observed_at_ms": 1798475619018,
  "page": 0,
  "source_url": "https://opengameart.org/latest/rss.xml"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].nid` | The unique numeric node ID identifying the art submission. |
| `items[].title` | The display title of the submitted art asset. |
| `items[].art_type` | The submission category, such as 'Music' or '2D Art'. |
| `items[].author_name` | The username of the artist who published the submission. |
| `items[].licenses[]` | The legal licenses applied to the asset, such as 'CC0' or 'CC-BY 4.0'. |
| `items[].published_at` | The UTC timestamp when the item was published, in ISO 8601 format. |
| `items[].preview_audio_url` | Direct URL to a preview audio file, or null if no audio preview exists. |
| `items[].preview_image_url` | Direct URL to a preview image thumbnail, or null if unavailable. |
| `next_page` | The zero-based index of the subsequent page of results. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the feed was retrieved. |

### Notes

- Pagination uses the zero-based 'page' integer parameter, returning 10 items per page.
- Preview fields like 'preview_audio_url' and 'preview_image_url' evaluate to null when media is not available.
- For querying specific asset categories or keywords rather than an unfiltered feed, use [opengameart/search-art](search-art.md).
- Fetch full details or raw file downloads for an entry by passing its 'nid' to [opengameart/get-art](get-art.md).
- Data comes from OpenGameArt.org and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/opengameart/list-latest.json`](../../../catalog/models/opengameart/list-latest.json) · Store page: https://www.sandbase.ai/model/opengameart/list-latest
