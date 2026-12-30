# DVIDS US Defense Public Media Archive List by Tag API: pricing, parameters and code examples

`dvidshub/list-by-tag` · data API · DVIDS US Defense Public Media Archive · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dvids-us-defense-public-media-archive.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dvidshub%2Flist-by-tag#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding DVIDS news, imagery, videos, and releases tagged with a specific military service, operation, or topic.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dvidshub%2Flist-by-tag#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dvidshub%2Flist-by-tag#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dvidshub/list-by-tag", "tag": "navy"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dvidshub/list-by-tag', {'tag': 'navy'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dvidshub/list-by-tag", {
  "tag": "navy"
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
	result, err := c.Run(ctx, "dvidshub/list-by-tag", sandbase.Params{
		"tag": "navy",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dvidshub/list-by-tag` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tag` | string | yes | DVIDS tag slug (e.g. 'navy', 'army', 'air-force', 'nato').  |
| `limit` | number |  | Maximum number of items to return (default 20, max 100).  |
| `media_type` | string |  | Optional filter to restrict returned items to one media type.  |

## Details

This API retrieves public US military media releases and assets tagged with a specific DVIDS topic or service slug. It requires a topic tag such as 'navy' or 'army' and accepts optional parameters to limit result counts or filter by media type.

### Use cases

- Tracking newly published photography and imagery associated with specific branches like the Navy or Marines.
- Aggregating military news articles covering international alliances or operations such as NATO.
- Displaying recent defense media releases with titles and thumbnail previews in a topical news feed.
- Archiving asset metadata and direct media links related to specialized military topics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dvidshub/list-by-tag" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"tag": "navy"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of items to return (default 20, max 100). |
| `media_type` | string | No | Optional filter to restrict returned items to one media type. |
| `tag` | string | Yes | DVIDS tag slug (e.g. 'navy', 'army', 'air-force', 'nato'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "feed_title": "DVIDS Tag RSS Feed: navy",
  "items": [
    {
      "asset_id": "10177845",
      "asset_type": "image",
      "author": "Chief Petty Officer Jose Jaen",
      "description": "Culinary Specialist 2nd Class Jeff Oseiowusu carves roast beef during a Christmas Day meal at the Silver Dolphin Bistro aboard Joint Base Pearl Harbor-Hickam...",
      "guid": "image:10177845",
      "published_at": "Fri, 25 Dec 2026 19:59:55 -0500",
      "thumbnail_url": "https://d1ldvf68ux039x.cloudfront.net/thumbs/photos/2612/10177845/250w_q95.jpg",
      "title": "Silver Dolphin Bistro Serves Christmas Day Meal to Service Members at JBPHH [Image 2 of 2]",
      "url": "https://www.dvidshub.net/image/10177845/silver-dolphin-bistro-serves-christmas-day-meal-service-members-jbphh"
    }
  ],
  "source_url": "https://www.dvidshub.net/rss/tag/navy",
  "tag": "navy",
  "total": 20
}
```

### Response fields

| Field | Meaning |
|---|---|
| `feed_title` | The title of the generated DVIDS topic feed. |
| `tag` | The tag slug used to filter the media items. |
| `total` | The total number of items returned in the response array. |
| `source_url` | The direct web URL to the underlying DVIDS RSS feed for the tag. |
| `items[].asset_id` | The unique numeric identifier for the media asset. |
| `items[].asset_type` | The format category of the asset, such as 'image' or 'news'. |
| `items[].author` | The name and rank or title of the military journalist or creator. |
| `items[].published_at` | The publication date and time formatted as an RFC 2822 timestamp string. |
| `items[].thumbnail_url` | The direct image URL for the asset's preview thumbnail. |
| `items[].url` | The canonical URL to the release page on DVIDS Hub. |

### Notes

- The `limit` parameter defaults to 20 items and accepts a maximum value of 100.
- You can restrict returned entries to a single format, such as articles or videos, using the `media_type` parameter.
- To retrieve releases from specific military commands rather than topical tags, use [dvidshub/list-unit-releases](list-unit-releases.md), or track curated highlights via [dvidshub/list-feature-releases](list-feature-releases.md).
- Data comes from DVIDS US Defense Public Media Archive and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dvidshub/list-by-tag.json`](../../../catalog/models/dvidshub/list-by-tag.json) · Store page: https://www.sandbase.ai/model/dvidshub/list-by-tag
