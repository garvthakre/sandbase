# Vimeo Video Details API: pricing, parameters and code examples

`vimeo/get-video` · data API · Vimeo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vimeo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vimeo%2Fget-video#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a Vimeo video id or URL and need its metadata and stats.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vimeo%2Fget-video#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vimeo%2Fget-video#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vimeo/get-video", "video_id": "76979871"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vimeo/get-video', {'video_id': '76979871'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vimeo/get-video", {
  "video_id": "76979871"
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
	result, err := c.Run(ctx, "vimeo/get-video", sandbase.Params{
		"video_id": "76979871",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vimeo/get-video` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `video_id` | string | yes | Numeric Vimeo video id or a vimeo.com / player.vimeo.com video URL containing it.  |

## Details

This API returns metadata, engagement statistics, dimensions, and ownership information for a single public Vimeo video. It requires either a numeric video ID or a standard Vimeo URL as input. Non-existent videos or private videos return a not found response.

### Use cases

- Displaying video titles, durations, and preview thumbnails in an external catalog or CMS.
- Tracking engagement metrics such as likes and comments over time for public videos.
- Validating video width, height, and content ratings before embedding on a website.
- Checking whether a video has caption files available prior to fetching full subtitle tracks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vimeo/get-video" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"video_id": "76979871"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `video_id` | string | Yes | Numeric Vimeo video id or a vimeo.com / player.vimeo.com video URL containing it. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [],
  "comments": 60,
  "content_rating": [
    "safe"
  ],
  "country": "US",
  "created_time": "2013-10-15T18:08:29+00:00",
  "description": "It may look (mostly) the same on the surface, but under the hood we totally rebuilt our player. Here’s a quick rundown of some of the coolest new features:\n\n...",
  "duration_seconds": 62,
  "height": 720,
  "language": "en",
  "license": null,
  "likes": 2378,
  "modified_time": "2026-12-28T04:08:10+00:00",
  "observed_at_ms": 1798437316629,
  "owner": {
    "name": "Vimeo",
    "url": "https://vimeo.com/staff",
    "user_id": "152184"
  },
  "plays": null,
  "privacy": {
    "download": false,
    "embed": "public",
    "view": "anybody"
  },
  "release_time": "2013-10-15T18:08:29+00:00",
  "tags": [],
  "text_track_count": 4,
  "thumbnail_url": "https://i.vimeocdn.com/video/452001751-8216e0571c251a09d7a8387550942d89f7f86f6398f8ed886e639b0dd50d3c90-d_1920x1080?&r=pad&region=us",
  "title": "The New Vimeo Player (You Know, For Videos)",
  "uri": "/videos/76979871",
  "url": "https://vimeo.com/staff/player",
  "video_id": "76979871",
  "width": 1280
}
```

### Response fields

| Field | Meaning |
|---|---|
| `video_id` | Unique numeric identifier for the video represented as a string. |
| `duration_seconds` | Total duration of the video expressed in seconds. |
| `width` | Horizontal video resolution in pixels. |
| `height` | Vertical video resolution in pixels. |
| `likes` | Total number of likes recorded for the video. |
| `plays` | Total play count, or null if the video owner chose to hide view metrics. |
| `privacy.view` | Permission level determining who can watch the video, such as "anybody". |
| `owner.user_id` | Numeric Vimeo account identifier of the user who uploaded the video. |
| `thumbnail_url` | Direct URL pointing to the primary thumbnail image for the video. |
| `text_track_count` | Number of uploaded subtitle and caption tracks attached to the video. |

### Notes

- The video_id parameter accepts either a bare numeric ID (such as "76979871") or a full vimeo.com or player.vimeo.com video URL.
- Private videos cannot be viewed anonymously and will result in a not_found error, matching the response for an invalid ID.
- The plays field returns null whenever the video uploader has disabled public play count visibility.
- To retrieve spoken dialogue or subtitle files, query [vimeo/get-video-transcript](get-video-transcript.md) or [vimeo/list-video-text-tracks](list-video-text-tracks.md).
- Data comes from Vimeo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vimeo/get-video.json`](../../../catalog/models/vimeo/get-video.json) · Store page: https://www.sandbase.ai/model/vimeo/get-video
