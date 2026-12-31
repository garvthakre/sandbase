# Spreaker Episode Details API: pricing, parameters and code examples

`spreaker/get-episode` · data API · Spreaker · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/spreaker.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=spreaker%2Fget-episode#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have an episode_id or a spreaker.com/episode/ URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=spreaker%2Fget-episode#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=spreaker%2Fget-episode#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "spreaker/get-episode", "episode_id": 49908357}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('spreaker/get-episode', {'episode_id': 49908357})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("spreaker/get-episode", {
  "episode_id": 49908357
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
	result, err := c.Run(ctx, "spreaker/get-episode", sandbase.Params{
		"episode_id": 49908357,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/spreaker/get-episode` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A www.spreaker.com/episode/{slug}--{episode_id} URL (the id after the final `--` is used).  |
| `episode_id` | number |  | Spreaker episode id.  |

## Details

Returns public details for a single Spreaker podcast episode, including its title, description, audio URLs, duration, engagement counts, and embedded show and author profiles. It accepts either a numeric Spreaker episode ID or a full episode page URL.

### Use cases

- Displaying detailed podcast episode metadata and audio players on a web application.
- Fetching direct MP3 download and playback links for media archival or offline processing.
- Extracting episode descriptions, publish dates, and RSS GUIDs for podcast directory indexing.
- Retrieving the parent show and author identifiers to link back to broader series profiles.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/spreaker/get-episode" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"episode_id": 49908357}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `episode_id` | number | No | Spreaker episode id. |
| `url` | string | No | A www.spreaker.com/episode/{slug}--{episode_id} URL (the id after the final `--` is used). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "ai_generated": false,
  "author": {
    "fullname": "Yuvraj Singh",
    "image_original_url": "https://d3wo5wojvuv7l.cloudfront.net/images.spreaker.com/original/1bb35dd35475eebcfb054a5efbffa055.jpg",
    "image_url": "https://d3wo5wojvuv7l.cloudfront.net/t_square_limited_160/images.spreaker.com/original/1bb35dd35475eebcfb054a5efbffa055.jpg",
    "site_url": "https://www.spreaker.com/user/yuvraj-singh--12797818",
    "user_id": 12797818
  },
  "author_id": 12797818,
  "chapters_count": 0,
  "description": "TikTok: https://www.tiktok.com/@syntopikon\r\nTwitter: https://twitter.com/syntopikon\r\nInstagram: https://www.instagram.com/syntopikon/\r\nYouTube: https://www.y...",
  "description_html": "TikTok: https://www.tiktok.com/@syntopikon<br />Twitter: https://twitter.com/syntopikon<br />Instagram: https://www.instagram.com/syntopikon/<br />YouTube: h...",
  "download_enabled": true,
  "download_url": "https://api.spreaker.com/v2/episodes/49908357/download.mp3",
  "duration_ms": 41910,
  "episode_id": 49908357,
  "episode_number": 0,
  "explicit": false,
  "image_original_url": "https://d3wo5wojvuv7l.cloudfront.net/images.spreaker.com/original/9e733053c4191b93647cdcef772683f9.jpg",
  "image_url": "https://d3wo5wojvuv7l.cloudfront.net/t_square_limited_160/images.spreaker.com/original/9e733053c4191b93647cdcef772683f9.jpg",
  "likes_count": 0,
  "messages_count": 0,
  "observed_at_ms": 1798478138739,
  "playback_url": "https://api.spreaker.com/v2/episodes/49908357/play.mp3",
  "published_at": "2022-06-06T22:00:02Z",
  "rss_guid": "https://api.spreaker.com/episode/49908357",
  "season_episode_type": "FULL",
  "season_number": 0,
  "show": {
    "ai_generated": false,
    "author_id": 12797818,
    "explicit": false,
    "image_original_url": "https://d3wo5wojvuv7l.cloudfront.net/images.spreaker.com/original/9e733053c4191b93647cdcef772683f9.jpg",
    "image_url": "https://d3wo5wojvuv7l.cloudfront.net/t_square_limited_160/images.spreaker.com/original/9e733053c4191b93647cdcef772683f9.jpg",
    "last_episode_at": "2022-08-31T22:00:02Z",
    "show_id": 5455815,
    "site_url": "https://www.spreaker.com/podcast/daily-history--5455815",
    "slug": "daily-history",
    "title": "Daily History"
  },
  "show_id": 5455815,
  "site_url": "https://www.spreaker.com/episode/how-bloomberg-started-bloomberg--49908357",
  "slug": "how-bloomberg-started-bloomberg",
  "title": "How Bloomberg started Bloomberg",
  "transcript_type": null,
  "transcript_url": null,
  "type": "RECORDED",
  "waveform_url": "https://d3770qakewhkht.cloudfront.net/episode_49908357.gz.json?v=A9RRkt"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `episode_id` | Unique numerical identifier for the episode. |
| `title` | Public title of the episode. |
| `description` | Plain text summary and show notes for the episode. |
| `duration_ms` | Total duration of the audio file in milliseconds. |
| `published_at` | UTC timestamp indicating when the episode was published, formatted in ISO 8601. |
| `playback_url` | URL pointing to the streamable MP3 audio file. |
| `download_url` | URL used to download the episode MP3 file directly. |
| `author.fullname` | Display name of the author who published the episode. |
| `show.show_id` | Numerical identifier of the parent show containing this episode. |
| `waveform_url` | URL to the compressed JSON file containing audio waveform data for player visualization. |

### Notes

- You must provide either `episode_id` or a full `url` in the format `https://www.spreaker.com/episode/{slug}--{episode_id}`.
- When using the `url` parameter, the endpoint extracts and uses the ID after the final `--` delimiter.
- To retrieve all episodes belonging to the parent show, use [spreaker/list-show-episodes](list-show-episodes.md) with the returned `show_id`.
- Data comes from Spreaker and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/spreaker/get-episode.json`](../../../catalog/models/spreaker/get-episode.json) · Store page: https://www.sandbase.ai/model/spreaker/get-episode
