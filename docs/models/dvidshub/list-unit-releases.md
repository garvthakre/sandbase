# DVIDS US Defense Public Media Archive List Unit Releases API: pricing, parameters and code examples

`dvidshub/list-unit-releases` · data API · DVIDS US Defense Public Media Archive · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dvids-us-defense-public-media-archive.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dvidshub%2Flist-unit-releases#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Pull public media releases and metadata from a specific US military unit using a unit ID, with options to filter by media type and result limit.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dvidshub%2Flist-unit-releases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dvidshub%2Flist-unit-releases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dvidshub/list-unit-releases", "unit_id": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dvidshub/list-unit-releases', {'unit_id': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dvidshub/list-unit-releases", {
  "unit_id": 10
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
	result, err := c.Run(ctx, "dvidshub/list-unit-releases", sandbase.Params{
		"unit_id": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dvidshub/list-unit-releases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of items to return (default 20, max 100).  |
| `unit_id` | number | yes | Numeric DVIDS military unit ID (e.g. 218 for 305th Mobile Public Affairs Detachment).  |
| `media_type` | string |  | Optional filter to restrict returned items to one media type.  |

## Details

This API retrieves public media releases published by a specific US military unit on DVIDS. It requires a numeric unit ID and accepts optional parameters to limit the number of results or filter by media type. The response includes release metadata such as titles, authors, asset links, publication timestamps, and media types.

### Use cases

- Monitor public affairs broadcasts, photos, and articles published by a specific military brigade or detachment.
- Ingest official military press releases and media updates directly into a news aggregation feed.
- Track visual media production and video releases over time for an assigned unit ID.
- Collect direct links and thumbnail URLs for government-produced military imagery and videos.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dvidshub/list-unit-releases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"unit_id": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of items to return (default 20, max 100). |
| `media_type` | string | No | Optional filter to restrict returned items to one media type. |
| `unit_id` | number | Yes | Numeric DVIDS military unit ID (e.g. 218 for 305th Mobile Public Affairs Detachment). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "feed_title": "DVIDS Unit RSS Feed: 1st Brigade Combat Team, 101st Airborne Division (AA) Public Affairs",
  "items": [
    {
      "asset_id": "904237",
      "asset_type": "video",
      "author": "Sgt. 1st Class Dani Debehets",
      "description": "SSG Austin Lehman shows how Eagle Werks gave him the tools and supplies needed to bring his concept a reality, expanding on mortar training for soldiers.",
      "guid": "video:904237",
      "published_at": "Thu, 16 Nov 2023 11:29:35 -0500",
      "thumbnail_url": "https://d1ldvf68ux039x.cloudfront.net/thumbs/frames/video/2311/904237/DOD_109998015.0000001/250w_q95.jpg",
      "title": "Eagle Werks - SSG Austin Lehman",
      "url": "https://www.dvidshub.net/video/904237/eagle-werks-ssg-austin-lehman"
    }
  ],
  "source_url": "https://www.dvidshub.net/rss/unit/10",
  "total": 20,
  "unit_id": 10
}
```

### Response fields

| Field | Meaning |
|---|---|
| `feed_title` | The title of the RSS feed associated with the unit, including the unit's official name. |
| `unit_id` | The numeric identifier of the DVIDS military unit queried. |
| `total` | The number of items returned in the current response. |
| `source_url` | The direct URL to the public RSS feed for the unit on DVIDS. |
| `items[].asset_id` | The unique numeric identifier for the specific media asset as a string. |
| `items[].asset_type` | The category of media asset, such as 'video' or 'image'. |
| `items[].author` | The full name and rank or title of the content creator who produced the asset. |
| `items[].published_at` | The date and time the item was published, formatted as an RFC 2822 timestamp with timezone offset. |
| `items[].thumbnail_url` | The URL to a preview thumbnail image for the asset, or null if no thumbnail is available. |
| `items[].url` | The direct public web page URL on DVIDS for viewing the media asset. |

### Notes

- The 'unit_id' field requires an integer corresponding to an existing DVIDS military unit.
- The 'limit' parameter accepts values up to 100 and defaults to 20 items per request.
- Results can be restricted to a single asset category by passing 'media_type' (e.g., 'news', 'image', or 'video').
- To browse releases organized by topic rather than unit, use [dvidshub/list-by-tag](list-by-tag.md).
- Data comes from DVIDS US Defense Public Media Archive and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dvidshub/list-unit-releases.json`](../../../catalog/models/dvidshub/list-unit-releases.json) · Store page: https://www.sandbase.ai/model/dvidshub/list-unit-releases
