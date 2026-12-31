# Twitch Video Details API: pricing, parameters and code examples

`twitch/get-video` · data API · Twitch · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/twitch.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twitch%2Fget-video#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When you have a video id or a twitch.tv/videos/<id> URL and need its metadata and timeline before fetching playback.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twitch%2Fget-video#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twitch%2Fget-video#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twitch/get-video", "video_id": "2969406777"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twitch/get-video', {'video_id': '2969406777'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twitch/get-video", {
  "video_id": "2969406777"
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
	result, err := c.Run(ctx, "twitch/get-video", sandbase.Params{
		"video_id": "2969406777",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twitch/get-video` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted twitch.tv/videos/<id> URL; alternative to the identifier field.  |
| `video_id` | string |  | Numeric video (VOD) id, as in `www.twitch.tv/videos/<id>`. Pattern: ^[0-9]{1,20}$.  |

## Details

This API retrieves detailed metadata and timeline data for a single Twitch video (VOD). It returns attributes such as broadcast status, runtime, view counts, game categories, chapter marks, muted audio segments, and storyboard preview URLs. Requests require either a numeric video ID or a standard Twitch video URL.

### Use cases

- Verify VOD duration, status, and recording timestamps before scheduling archival downloads.
- Locate game category transitions and chapter markers across a multi-hour broadcast.
- Identify DMCA-muted audio timestamp ranges before generating highlights or clips.
- Fetch storyboard URLs to render interactive scrub bar thumbnails in custom video players.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twitch/get-video" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"video_id": "2969406777"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | No | A pasted twitch.tv/videos/<id> URL; alternative to the identifier field. |
| `video_id` | string | No | Numeric video (VOD) id, as in `www.twitch.tv/videos/<id>`. Pattern: ^[0-9]{1,20}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "box_art_url_template": "https://static-cdn.jtvnw.net/ttv-boxart/491931_IGDB-{width}x{height}.jpg",
  "chapters": [],
  "muted_segments": [],
  "observed_at_ms": 1798333353750,
  "owner": {
    "display_name": "shroud",
    "id": "37402112",
    "is_affiliate": false,
    "is_partner": true,
    "login": "shroud",
    "profile_image_url": "https://static-cdn.jtvnw.net/jtv_user_pictures/c754eebf-745b-4e0a-814a-10bcaecaabbc-profile_image-70x70.png",
    "url": "https://www.twitch.tv/shroud"
  },
  "source": "twitch.tv",
  "tags": [],
  "video": {
    "animated_preview_url": "https://d2nvs31859zcd8.cloudfront.net/156b71ad523c5f6879c0_shroud_318173138551_1798303029/storyboards/2969406777-strip-0.jpg",
    "broadcast_type": "ARCHIVE",
    "created_at": "2026-12-26T16:37:14Z",
    "description": null,
    "game": {
      "display_name": "Escape from Tarkov",
      "id": "491931",
      "slug": "escape-from-tarkov",
      "url": "https://www.twitch.tv/directory/category/escape-from-tarkov"
    },
    "id": "2969406777",
    "language": "en",
    "length_seconds": 30319,
    "published_at": "2026-12-26T16:37:14Z",
    "recorded_at": "2026-12-26T16:37:13Z",
    "status": "RECORDING",
    "storage_path": "156b71ad523c5f6879c0_shroud_318173138551_1798303029",
    "storyboard_info_url": "https://d2nvs31859zcd8.cloudfront.net/156b71ad523c5f6879c0_shroud_318173138551_1798303029/storyboards/2969406777-info.json",
    "thumbnail_url": "https://vod-secure.twitch.tv/_404/404_processing_640x360.png",
    "title": "HAPPY HOLIDAYS!! I NEED A FPS IN MY LIFE SO HERE WE ARE !!",
    "url": "https://www.twitch.tv/videos/2969406777",
    "view_count": 827
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `video.id` | Unique numeric identifier of the video as a string. |
| `video.title` | Title of the video broadcast. |
| `video.length_seconds` | Total duration of the video measured in seconds. |
| `video.status` | Processing status of the video, such as RECORDING. |
| `video.game.display_name` | Name of the game or stream category associated with the video. |
| `owner.login` | Lowercase username of the Twitch channel that owns the video. |
| `chapters` | List of chapter markers noting category changes with offset and duration. |
| `muted_segments` | List of time intervals where audio was muted due to copyright detections. |
| `video.storyboard_info_url` | URL to the storyboard manifest JSON used to display seek-bar preview images. |

### Notes

- Provide either `video_id` (a numeric string) or `url` (in the format `https://www.twitch.tv/videos/<id>`).
- The `chapters` and `muted_segments` arrays return empty if no category switches or audio mutes occurred.
- To retrieve historical chat messages recorded during this broadcast, use [twitch/get-video-chat](get-video-chat.md).
- To find video IDs for a specific creator, use [twitch/list-channel-videos](list-channel-videos.md).
- Data comes from Twitch and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twitch/get-video.json`](../../../catalog/models/twitch/get-video.json) · Store page: https://www.sandbase.ai/model/twitch/get-video
