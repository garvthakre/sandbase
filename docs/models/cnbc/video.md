# CNBC Video API: pricing, parameters and code examples

`cnbc/video` · data API · CNBC · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cnbc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cnbc%2Fvideo#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

A search or feed result has type cnbcvideo and you need the playback URLs or duration.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cnbc%2Fvideo#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cnbc%2Fvideo#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cnbc/video", "id": 108308939}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cnbc/video', {'id': 108308939})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cnbc/video", {
  "id": 108308939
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
	result, err := c.Run(ctx, "cnbc/video", sandbase.Params{
		"id": 108308939,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cnbc/video` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | number | yes | CNBC video asset id.  |

## Details

This API retrieves metadata and media streaming links for a single CNBC video asset. It takes a numeric video asset ID as input and returns the headline, description, duration, publication timestamps, thumbnail image, and direct playback links. It also provides an array of media encodings across different bitrates and container formats.

### Use cases

- Stream CNBC video clips directly in web or mobile video players using provided HLS or MP4 URLs.
- Display video preview cards with thumbnails, titles, and runtimes in financial news dashboards.
- Fetch complete video stream details when an item returned by [cnbc/search-news](search-news.md) has the type `cnbcvideo`.
- Categorize and index television segments using associated broadcast section names and related tags.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cnbc/video" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": 108308939}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | number | Yes | CNBC video asset id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "authors": [],
  "brand": "cnbc",
  "date_last_published": "2026-05-19T11:21:53+0000",
  "date_published": "2026-05-19T11:21:53+0000",
  "description": "House Financial Services Committee Chairman Rep. French Hill (R-Ark.) joins 'Squawk Box' to discuss the details of the bipartisan housing bill, President Tru...",
  "duration_seconds": 559,
  "encodings": [
    {
      "bitrate": 1,
      "url": "https://cnbcawsmpvod.akamaized.net/out/v1/b14342f1030346739ea9a90f2c34404e/54fbf64382f04b94bb69340d5528ff8b/26cdcccd8cb84f5398bc0124836d47ee/master.m3u8"
    }
  ],
  "headline": "Rep. French Hill on fate of bipartisan housing bill, Pres. Trump's stock trading activity",
  "id": 108308939,
  "observed_at_ms": 1798442311964,
  "playback_url": "https://cnbcawsmpvod.akamaized.net/out/v1/b14342f1030346739ea9a90f2c34404e/54fbf64382f04b94bb69340d5528ff8b/26cdcccd8cb84f5398bc0124836d47ee/master.m3u8",
  "premium": false,
  "related_tags": [
    {
      "name": "Neutral",
      "url": "https://www.cnbc.com/search/?query=Neutral"
    }
  ],
  "section": {
    "id": 15838368,
    "title": "Squawk Box",
    "url": "https://www.cnbc.com/squawk-box-us/"
  },
  "thumbnail": "https://image.cnbcfm.com/api/v1/image/108308940-17791884881779188484-46044229351-1080pnbcnews.jpg?v=1779188487",
  "ticker_symbols": [],
  "type": "cnbcvideo",
  "upload_date": "2026-05-19T11:01:27+0000",
  "url": "https://www.cnbc.com/video/2026/05/19/rep-french-hill-on-fate-of-bipartisan-housing-bill-pres-trumps-stock-trading-activity.html",
  "vcps_id": 7000413364
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique numeric identifier for the video asset. |
| `headline` | The title or headline of the video clip. |
| `description` | A summary of the video segment content. |
| `duration_seconds` | The total duration of the video in seconds. |
| `playback_url` | The primary master HLS stream URL (.m3u8) for adaptive bitrate video playback. |
| `encodings[].bitrate` | The stream bitrate for this encoding profile in bits per second. |
| `encodings[].url` | Direct URL for the specific video file or playlist encoding. |
| `thumbnail` | URL for the video's preview image. |
| `section.title` | The name of the CNBC program or site section the video belongs to. |
| `date_published` | Timestamp of initial publication formatted in ISO 8601 with timezone offset. |

### Notes

- The request requires a valid numeric `id` corresponding to a CNBC video asset.
- This endpoint is designed to resolve playback details for items identified with the `cnbcvideo` type in [cnbc/search-news](search-news.md) or [cnbc/section-articles](section-articles.md).
- The `encodings` array contains both HLS master playlists and progressive download MP4 files at varying bitrates.
- Arrays such as `authors` and `ticker_symbols` will return empty if no individual contributors or stock tickers are associated with the segment.
- Data comes from CNBC and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cnbc/video.json`](../../../catalog/models/cnbc/video.json) · Store page: https://www.sandbase.ai/model/cnbc/video
