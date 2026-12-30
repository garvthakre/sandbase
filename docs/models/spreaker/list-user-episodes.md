# Spreaker List User Episodes API: pricing, parameters and code examples

`spreaker/list-user-episodes` · data API · Spreaker · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/spreaker.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=spreaker%2Flist-user-episodes#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Follow everything one publisher releases regardless of show.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=spreaker%2Flist-user-episodes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=spreaker%2Flist-user-episodes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "spreaker/list-user-episodes", "user_id": 17859931}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('spreaker/list-user-episodes', {'user_id': 17859931})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("spreaker/list-user-episodes", {
  "user_id": 17859931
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
	result, err := c.Run(ctx, "spreaker/list-user-episodes", sandbase.Params{
		"user_id": 17859931,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/spreaker/list-user-episodes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A www.spreaker.com/user/{slug}--{user_id} URL (the id after the final `--` is used).  |
| `limit` | number |  | Page size, 1-100 (Spreaker caps pages at 100). Default 20.  |
| `cursor` | string |  | Opaque continuation from a previous page's next_cursor (cursor-based on this endpoint). Pattern: ^last_id:[0-9]{1,12}$.  |
| `user_id` | number |  | Spreaker user id.  |

## Details

This API retrieves a chronological list of listenable podcast episodes published across all shows owned by a specific Spreaker account, ordered newest first. It requires either a numeric user ID or a standard Spreaker user profile URL. Each entry includes playback links, media asset URLs, duration, and show associations.

### Use cases

- Aggregate a unified chronological feed of all audio content released by a specific publisher across multiple shows.
- Monitor an account to detect and index newly published episodes as soon as they go live.
- Extract direct MP3 playback and download URLs for an entire creator catalog.
- Display an author's complete podcasting portfolio on an external website or mobile app.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/spreaker/list-user-episodes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"user_id": 17859931}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Opaque continuation from a previous page's next_cursor (cursor-based on this endpoint). Pattern: ^last_id:[0-9]{1,12}$. |
| `limit` | number | No | Page size, 1-100 (Spreaker caps pages at 100). Default 20. |
| `url` | string | No | A www.spreaker.com/user/{slug}--{user_id} URL (the id after the final `--` is used). |
| `user_id` | number | No | Spreaker user id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "items": [
    {
      "ai_generated": false,
      "author_id": 17859931,
      "description": "Plague of Pythons by Frederik Pohl.\n\nIn a post-apocalyptic world where every government in the world has been overrun by its own military machinery, only to ...",
      "description_html": "Plague of Pythons by Frederik Pohl.<br /><br />In a post-apocalyptic world where every government in the world has been overrun by its own military machinery...",
      "download_enabled": true,
      "download_url": "https://api.spreaker.com/v2/episodes/77255735/download.mp3",
      "duration_ms": 15177390,
      "episode_id": 77255735,
      "explicit": false,
      "image_original_url": "https://d3wo5wojvuv7l.cloudfront.net/images.spreaker.com/original/106c3cb5fef8561682cd12e82d951470.jpg",
      "image_url": "https://d3wo5wojvuv7l.cloudfront.net/t_square_limited_160/images.spreaker.com/original/106c3cb5fef8561682cd12e82d951470.jpg",
      "playback_url": "https://api.spreaker.com/v2/episodes/77255735/play.mp3",
      "published_at": "2026-12-28T16:00:06Z",
      "rss_guid": "https://api.spreaker.com/episode/77255735",
      "show_id": 6341690,
      "site_url": "https://www.spreaker.com/episode/plague-of-pythons-frederik-pohl--77255735",
      "slug": "plague-of-pythons-frederik-pohl",
      "title": "Plague of Pythons - Frederik Pohl",
      "transcript_type": null,
      "transcript_url": null,
      "type": "RECORDED",
      "waveform_url": "https://d3770qakewhkht.cloudfront.net/episode_77255735.gz.json?v=TC7RYp"
    }
  ],
  "next_cursor": "last_id:77255607",
  "observed_at_ms": 1798478146948
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of episode items returned in the current response page. |
| `items[].episode_id` | The unique numeric identifier for the episode. |
| `items[].title` | The title of the episode as a plain text string. |
| `items[].duration_ms` | The length of the episode audio expressed in milliseconds. |
| `items[].playback_url` | The direct URL to stream the episode audio file. |
| `items[].download_url` | The direct URL used to download the episode MP3 file. |
| `items[].show_id` | The unique numeric identifier of the show to which the episode belongs. |
| `items[].published_at` | The publication date and time formatted as an ISO 8601 UTC timestamp. |
| `items[].waveform_url` | A CloudFront URL pointing to the compressed JSON waveform visualization data for the episode. |
| `next_cursor` | An opaque pagination string formatted as 'last_id:<id>' to pass into the cursor parameter for fetching the next page. |

### Notes

- Identify the publisher using either the numeric `user_id` or a `url` string ending in `--{user_id}`.
- Page sizes can be configured between 1 and 100 via the `limit` parameter, with a default of 20.
- Pagination uses the `next_cursor` token from the response body passed into the `cursor` parameter on subsequent calls.
- To retrieve episodes isolated to a single podcast series rather than across the whole account, use [spreaker/list-show-episodes](list-show-episodes.md).
- Data comes from Spreaker and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/spreaker/list-user-episodes.json`](../../../catalog/models/spreaker/list-user-episodes.json) · Store page: https://www.sandbase.ai/model/spreaker/list-user-episodes
