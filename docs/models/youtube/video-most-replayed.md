# YouTube Most Replayed Video Segments API: pricing, parameters and code examples

`youtube/video-most-replayed` · data API · YouTube · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/youtube.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=youtube%2Fvideo-most-replayed#inspect)

**Price:** variable (reference: $0.00141) · **Modes:** sync

Get the most replayed progress bar curve and engagement peaks for a YouTube video using its ID or URL.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.00141**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=youtube%2Fvideo-most-replayed#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=youtube%2Fvideo-most-replayed#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "youtube/video-most-replayed", "url": "https://www.youtube.com/watch?v=dQw4w9WgXcQ"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('youtube/video-most-replayed', {'url': 'https://www.youtube.com/watch?v=dQw4w9WgXcQ'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("youtube/video-most-replayed", {
  "url": "https://www.youtube.com/watch?v=dQw4w9WgXcQ"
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
	result, err := c.Run(ctx, "youtube/video-most-replayed", sandbase.Params{
		"url": "https://www.youtube.com/watch?v=dQw4w9WgXcQ",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/youtube/video-most-replayed` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | YouTube video ID. A Short uses the same ID as any other video.  |
| `url` | string |  | Full YouTube video URL. Shorts (youtube.com/shorts/...), youtu.be, live, and embed URLs all work.  |

## Details

This endpoint returns viewer replay intensity data and highlighted peak intervals for YouTube videos. Query using either a standard video ID or a full video URL. Videos with low view counts may not contain curve data.

### Use cases

- Identify the most engaging timestamps in long-form videos for automated highlight generation.
- Analyze viewer attention and repeat viewing patterns across specific chapters.
- Locate popular video sections to choose optimal frames for thumbnails or preview clips.
- Evaluate audience interest spikes across competitor video catalogs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/youtube/video-most-replayed" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.youtube.com/watch?v=dQw4w9WgXcQ"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | No | YouTube video ID. A Short uses the same ID as any other video. |
| `url` | string | No | Full YouTube video URL. Shorts (youtube.com/shorts/...), youtu.be, live, and embed URLs all work. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "channel": "Rick Astley",
    "curve": [
      {
        "durationMs": 2140,
        "intensity": 1,
        "startMs": 0
      }
    ],
    "id": "dQw4w9WgXcQ",
    "peaks": [
      {
        "endMs": 6420,
        "peakMs": 2140,
        "startMs": 0
      }
    ],
    "title": "Rick Astley - Never Gonna Give You Up (Official Video) (4K Remaster)",
    "views": 1850802531
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `found` | Indicates whether replay curve metrics are available for the video. |
| `data.id` | The unique identifier of the YouTube video. |
| `data.title` | The title of the video. |
| `data.channel` | The name of the channel that uploaded the video. |
| `data.views` | The total view count recorded for the video. |
| `data.curve[].startMs` | The start timestamp of the curve interval in milliseconds. |
| `data.curve[].durationMs` | The duration of the curve interval in milliseconds. |
| `data.curve[].intensity` | A normalized score representing relative replay frequency for the interval. |
| `data.peaks[].peakMs` | The exact timestamp of the highest replay frequency within a peak in milliseconds. |

### Notes

- Accepts standard watch URLs, youtu.be short links, Shorts, live streams, embeds, or standalone video IDs.
- Videos with low watch time or view counts typically return empty curves or have found set to false.
- Intensity values are normalized relative to the maximum replay point across the duration of the video.

### Pricing

Billed at the data source's reported cost for the call, at most $0.00141 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/youtube/video-most-replayed.json`](../../../catalog/models/youtube/video-most-replayed.json) · Store page: https://www.sandbase.ai/model/youtube/video-most-replayed
