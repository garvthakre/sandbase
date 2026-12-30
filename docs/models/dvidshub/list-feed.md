# DVIDS US Defense Public Media Archive List Feed API: pricing, parameters and code examples

`dvidshub/list-feed` · data API · DVIDS US Defense Public Media Archive · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dvids-us-defense-public-media-archive.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dvidshub%2Flist-feed#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Retrieving the latest Department of Defense public news articles, photos, videos, audio clips, graphics, or publications from DVIDS.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dvidshub%2Flist-feed#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dvidshub%2Flist-feed#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dvidshub/list-feed", "media_type": "news"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dvidshub/list-feed', {'media_type': 'news'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dvidshub/list-feed", {
  "media_type": "news"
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
	result, err := c.Run(ctx, "dvidshub/list-feed", sandbase.Params{
		"media_type": "news",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dvidshub/list-feed` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of items to return (default 20, max 100).  |
| `query` | string |  | Optional case-insensitive keyword filter applied to item title, description, and author.  |
| `media_type` | string | yes | DVIDS media feed category.  |

## Details

This API retrieves recent public media items published by the US Department of Defense across categories such as news, images, videos, audio, publications, and graphics. It requires a target media category via the media_type parameter, with optional parameters to set the item count and filter records by keyword.

### Use cases

- Ingesting the latest military press releases into a defense news aggregator.
- Pulling newly released official Department of Defense photography and video thumbnails.
- Monitoring recent defense audio briefings and podcasts for automated transcription.
- Filtering incoming public media by keywords to track specific units, equipment, or operations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dvidshub/list-feed" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"media_type": "news"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of items to return (default 20, max 100). |
| `media_type` | string | Yes | DVIDS media feed category. |
| `query` | string | No | Optional case-insensitive keyword filter applied to item title, description, and author. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "feed_title": "DVIDS RSS Feed: News",
  "items": [
    {
      "asset_id": "582166",
      "asset_type": "news",
      "author": "Milt Spalding",
      "description": "U.S. Army Maj. Jacob S. Lee was promoted to lieutenant colonel during a ceremony in Mt. Washington, Ky., Dec. 4, recognizing his continued service and leader...",
      "guid": "news:582166",
      "published_at": "Mon, 28 Dec 2026 10:39:04 -0500",
      "thumbnail_url": "https://d1ldvf68ux039x.cloudfront.net/thumbs/photos/2612/10176735/250w_q95.jpg",
      "title": "Kentucky Army National Guard officer promoted to lieutenant colonel",
      "url": "https://www.dvidshub.net/news/582166/kentucky-army-national-guard-officer-promoted-lieutenant-colonel"
    }
  ],
  "media_type": "news",
  "source_url": "https://www.dvidshub.net/rss/news",
  "total": 20
}
```

### Response fields

| Field | Meaning |
|---|---|
| `feed_title` | The title of the requested DVIDS media category feed. |
| `media_type` | The media type identifier used for the feed query, such as news or image. |
| `source_url` | The origin URL for the official DVIDS RSS feed. |
| `total` | The total count of items returned in the response array. |
| `items[].asset_id` | The unique numerical identifier for the media asset. |
| `items[].title` | The headline or title of the media release. |
| `items[].author` | The name, rank, or byline of the person who created the asset. |
| `items[].published_at` | The publication timestamp formatted as an RFC 2822 date string with timezone offset. |
| `items[].thumbnail_url` | The direct HTTPS URL to a preview thumbnail image for the item. |
| `items[].url` | The web link to the complete article or media page on DVIDS Hub. |

### Notes

- The limit parameter controls result count; it defaults to 20 and accepts a maximum value of 100.
- The query parameter performs a case-insensitive keyword search across item titles, descriptions, and authors.
- To retrieve media organized by specific military units or tagged topics rather than global media types, use [dvidshub/list-unit-releases](list-unit-releases.md) or [dvidshub/list-by-tag](list-by-tag.md).
- Data comes from DVIDS US Defense Public Media Archive and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dvidshub/list-feed.json`](../../../catalog/models/dvidshub/list-feed.json) · Store page: https://www.sandbase.ai/model/dvidshub/list-feed
