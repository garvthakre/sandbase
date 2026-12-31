# Twitch Channel Videos API: pricing, parameters and code examples

`twitch/list-channel-videos` · data API · Twitch · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/twitch.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twitch%2Flist-channel-videos#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here for "what did this channel stream and when": pass a login (or a twitch.tv/<login>/videos URL) and chain the returned ids into get_video, get_video_playback or get_video_chat.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twitch%2Flist-channel-videos#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twitch%2Flist-channel-videos#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twitch/list-channel-videos", "limit": 5, "login": "shroud"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twitch/list-channel-videos', {'limit': 5, 'login': 'shroud'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twitch/list-channel-videos", {
  "limit": 5,
  "login": "shroud"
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
	result, err := c.Run(ctx, "twitch/list-channel-videos", sandbase.Params{
		"limit": 5,
		"login": "shroud",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twitch/list-channel-videos` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted twitch.tv/<login> or twitch.tv/<login>/videos URL; alternative to the identifier field.  |
| `sort` | string |  | Sort.  |
| `type` | string |  | ARCHIVE = past broadcasts (default).  |
| `limit` | number |  | Limit.  |
| `login` | string |  | Channel login (handle), case-insensitive; `www.twitch.tv/<login>`. Pattern: ^[A-Za-z0-9_]{1,25}$.  |

## Details

Returns a list of published videos for a specific Twitch channel, including past broadcasts, highlights, and uploads. It accepts a channel login handle or a full Twitch channel URL, with optional controls for result limit, sort order, and video type. Responses provide video metadata such as duration, view counts, game categories, and preview asset URLs.

### Use cases

- Retrieve the latest past broadcasts for a streamer to discover newly completed or ongoing streams.
- Fetch video IDs to pass into downstream endpoints for chat logs or video playback extraction.
- List the top-viewed stream archives for a creator using view-count sorting.
- Check whether a channel is currently live and recording a broadcast in real time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twitch/list-channel-videos" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"limit": 5, "login": "shroud"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `login` | string | No | Channel login (handle), case-insensitive; `www.twitch.tv/<login>`. Pattern: ^[A-Za-z0-9_]{1,25}$. |
| `sort` | string | No | Sort. |
| `type` | string | No | ARCHIVE = past broadcasts (default). |
| `url` | string | No | A pasted twitch.tv/<login> or twitch.tv/<login>/videos URL; alternative to the identifier field. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "channel": {
    "display_name": "shroud",
    "id": "37402112",
    "login": "shroud",
    "url": "https://www.twitch.tv/shroud"
  },
  "count": 5,
  "has_more": true,
  "observed_at_ms": 1798333267753,
  "sort": "TIME",
  "source": "twitch.tv",
  "total_count": 1631,
  "type": "ARCHIVE",
  "videos": [
    {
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
      "length_seconds": 30233,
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
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `channel.id` | Unique numerical identifier of the Twitch channel as a string. |
| `total_count` | Total number of videos in the channel's archive matching the query criteria. |
| `has_more` | Boolean flag indicating whether more videos exist beyond the returned page. |
| `videos[].id` | Unique numerical video identifier used in URLs and downstream video endpoints. |
| `videos[].title` | Title of the video broadcast or upload. |
| `videos[].status` | Recording status of the video, such as RECORDING for live streams or RECORDED for finished broadcasts. |
| `videos[].length_seconds` | Total length of the video in seconds. |
| `videos[].view_count` | Total number of views accumulated by the video. |
| `videos[].created_at` | Timestamp indicating when the video record was created, in ISO 8601 UTC format. |
| `videos[].game.display_name` | Name of the game category assigned to the stream or video. |

### Notes

- Channels can be identified either by handle via `login` (case-insensitive, 1–25 characters) or by passing a full Twitch URL in `url`.
- Results return a single page of up to 100 items; deeper pagination is restricted by Twitch integrity checks, but `has_more` and `total_count` indicate archive size.
- Returned `videos[].id` values can be passed directly to [twitch/get-video](get-video.md) or [twitch/get-video-chat](get-video-chat.md) for detailed stream data and recorded chat messages.
- Data comes from Twitch and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twitch/list-channel-videos.json`](../../../catalog/models/twitch/list-channel-videos.json) · Store page: https://www.sandbase.ai/model/twitch/list-channel-videos
