# Vimeo List User Videos API: pricing, parameters and code examples

`vimeo/list-user-videos` · data API · Vimeo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vimeo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vimeo%2Flist-user-videos#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You want a Vimeo member's or organisation's uploads, for example to find a talk and then fetch its transcript.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vimeo%2Flist-user-videos#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vimeo%2Flist-user-videos#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vimeo/list-user-videos", "user": "152184"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vimeo/list-user-videos', {'user': '152184'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vimeo/list-user-videos", {
  "user": "152184"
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
	result, err := c.Run(ctx, "vimeo/list-user-videos", sandbase.Params{
		"user": "152184",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vimeo/list-user-videos` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `sort` | string |  | Sort.  |
| `user` | string | yes | Vanity name (staff), numeric user id, or a https://vimeo.com/{name} profile URL.  |
| `per_page` | number |  | Per page.  |

## Details

This API returns a paginated list of public videos uploaded by a specific Vimeo user or organization, ordered newest first by default. It accepts a Vimeo vanity name, numeric user ID, or full profile URL, along with optional pagination and sorting parameters. Each item includes video metadata such as title, description, duration, upload timestamps, and engagement metrics.

### Use cases

- List all public recordings from a conference channel to index available talks.
- Monitor an organization's Vimeo profile for newly uploaded videos.
- Retrieve video IDs for a creator to subsequently fetch captions via [vimeo/get-video-transcript](get-video-transcript.md).
- Display a portfolio feed of recent uploads on an external website.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vimeo/list-user-videos" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"user": "152184"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page. |
| `per_page` | number | No | Per page. |
| `sort` | string | No | Sort. |
| `user` | string | Yes | Vanity name (staff), numeric user id, or a https://vimeo.com/{name} profile URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "country": "US",
  "next_page": 2,
  "observed_at_ms": 1798437318264,
  "page": 1,
  "per_page": 25,
  "total": 841,
  "videos": [
    {
      "comments": 0,
      "created_time": "2026-10-30T17:23:23+00:00",
      "description": "See Vimeo OTT's biggest experience update in years.\n\nLearn more about Vimeo OTT.",
      "duration_seconds": 40,
      "likes": 5,
      "owner": {
        "name": "Vimeo",
        "url": "https://vimeo.com/staff",
        "user_id": "152184"
      },
      "plays": null,
      "release_time": "2026-10-30T17:23:23+00:00",
      "thumbnail_url": "https://i.vimeocdn.com/video/2219399043-e44d69640e66c415166268af011256dbd065c061a0fe866fa7505009f40a5020-d_1920x1080?&r=pad&region=us",
      "title": "A new, modern streaming experience for Vimeo OTT",
      "uri": "/videos/1241393908",
      "url": "https://vimeo.com/1241393908",
      "video_id": "1241393908"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | The total number of public videos uploaded by the requested user. |
| `next_page` | The page number to request for the next set of results, or null if on the final page. |
| `videos[].video_id` | The unique numeric identifier of the video as a string. |
| `videos[].title` | The title of the uploaded video. |
| `videos[].description` | The text description associated with the video. |
| `videos[].duration_seconds` | The total length of the video measured in seconds. |
| `videos[].created_time` | The ISO 8601 timestamp indicating when the video was created or uploaded. |
| `videos[].likes` | The total count of likes the video has received. |
| `videos[].owner.user_id` | The numeric identifier of the video owner as a string. |

### Notes

- The `user` parameter accepts a numeric ID (such as `152184`), a vanity username (such as `staff`), or a full profile URL (such as `https://vimeo.com/staff`); unknown users return a `not_found` error.
- Pagination is controlled using `page` and `per_page`, with the next page number provided in the `next_page` response field.
- To retrieve individual video details or captions for items in this list, pass the `video_id` to [vimeo/get-video](get-video.md) or [vimeo/get-video-transcript](get-video-transcript.md).
- Data comes from Vimeo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vimeo/list-user-videos.json`](../../../catalog/models/vimeo/list-user-videos.json) · Store page: https://www.sandbase.ai/model/vimeo/list-user-videos
