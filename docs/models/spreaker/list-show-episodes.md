# Spreaker List Show Episodes API: pricing, parameters and code examples

`spreaker/list-show-episodes` · data API · Spreaker · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/spreaker.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=spreaker%2Flist-show-episodes#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Enumerate a show's episodes after get_show or search_shows.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=spreaker%2Flist-show-episodes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=spreaker%2Flist-show-episodes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "spreaker/list-show-episodes", "show_id": 6292482}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('spreaker/list-show-episodes', {'show_id': 6292482})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("spreaker/list-show-episodes", {
  "show_id": 6292482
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
	result, err := c.Run(ctx, "spreaker/list-show-episodes", sandbase.Params{
		"show_id": 6292482,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/spreaker/list-show-episodes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A www.spreaker.com/podcast/{slug}--{show_id} URL (the id after the final `--` is used).  |
| `limit` | number |  | Page size, 1-100 (Spreaker caps pages at 100). Default 20.  |
| `cursor` | string |  | Opaque continuation from a previous page's next_cursor (cursor-based on this endpoint). Pattern: ^last_id:[0-9]{1,12}$.  |
| `show_id` | number |  | Spreaker show id.  |
| `sorting` | string |  | Order of the listing. Keep the same value when passing a cursor.  |

## Details

This endpoint returns a paginated list of episodes for a specific podcast show, including audio stream URLs, download links, transcripts, and metadata. It requires either a numeric show ID (`show_id`) or a full Spreaker podcast URL (`url`). Requests can optionally configure sorting order, page size, and pagination cursors.

### Use cases

- Enumerate all episodes belonging to a podcast after identifying the show with get-show.
- Retrieve direct MP3 playback and download URLs to power custom audio players.
- Extract transcript URLs and text metadata for search indexing and content analysis.
- Synchronize and archive episode publication history and durations into an external database.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/spreaker/list-show-episodes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"show_id": 6292482}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Opaque continuation from a previous page's next_cursor (cursor-based on this endpoint). Pattern: ^last_id:[0-9]{1,12}$. |
| `limit` | number | No | Page size, 1-100 (Spreaker caps pages at 100). Default 20. |
| `show_id` | number | No | Spreaker show id. |
| `sorting` | string | No | Order of the listing. Keep the same value when passing a cursor. |
| `url` | string | No | A www.spreaker.com/podcast/{slug}--{show_id} URL (the id after the final `--` is used). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "items": [
    {
      "ai_generated": false,
      "author_id": 17978507,
      "description": "The latest in finance, economics and investment. Watch Tom and Paul LIVE every day on YouTube: http://bit.ly/3vTiACF. Bloomberg Surveillance hosted by Tom Ke...",
      "description_html": "The latest in finance, economics and investment. Watch Tom and Paul LIVE every day on YouTube: http://bit.ly/3vTiACF. Bloomberg Surveillance hosted by Tom Ke...",
      "download_enabled": true,
      "download_url": "https://api.spreaker.com/v2/episodes/77277715/download.mp3",
      "duration_ms": 1728210,
      "episode_id": 77277715,
      "explicit": false,
      "image_original_url": "https://d3wo5wojvuv7l.cloudfront.net/images.spreaker.com/original/ef48eeae71a31b6293138910e3c2d311.jpg",
      "image_url": "https://d3wo5wojvuv7l.cloudfront.net/t_square_limited_160/images.spreaker.com/original/ef48eeae71a31b6293138910e3c2d311.jpg",
      "playback_url": "https://api.spreaker.com/v2/episodes/77277715/play.mp3",
      "published_at": "2026-12-28T13:27:59Z",
      "rss_guid": "4a9878ab-b7f6-47e3-9733-b52e00dab88b",
      "show_id": 6292482,
      "site_url": "https://www.spreaker.com/episode/markets-react-to-cuba-and-geopolitical-tensions--77277715",
      "slug": "markets-react-to-cuba-and-geopolitical-tensions",
      "title": "Markets React to Cuba and Geopolitical Tensions",
      "transcript_type": "application/x-subrip",
      "transcript_url": "https://api.omny.fm/orgs/e73c998e-6e60-432f-8610-ae210140c5b1/clips/4a9878ab-b7f6-47e3-9733-b52e00dab88b/transcript?format=SubRip&t=1798464059",
      "type": "RECORDED",
      "waveform_url": "https://d3770qakewhkht.cloudfront.net/episode_77277715.gz.json?v=QGKDqc"
    }
  ],
  "next_cursor": "last_id:77052365",
  "observed_at_ms": 1798478144599
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].episode_id` | Unique numeric identifier for the episode. |
| `items[].title` | Title of the episode. |
| `items[].duration_ms` | Length of the episode audio in milliseconds. |
| `items[].published_at` | Publication timestamp in ISO 8601 UTC format. |
| `items[].playback_url` | Direct URL for streaming the episode MP3 audio. |
| `items[].download_url` | Direct URL for downloading the MP3 file when download_enabled is true. |
| `items[].transcript_url` | URL to the episode transcript file, formatted according to transcript_type (such as SubRip). |
| `items[].waveform_url` | URL to a gzipped JSON file containing audio waveform visualization data. |
| `next_cursor` | Opaque string token used in the cursor parameter to fetch the next page of results. |

### Notes

- Specify the show either by passing a numeric `show_id` or a Spreaker podcast URL in `url` ending with `--{show_id}`.
- Pagination uses `next_cursor`; pass this string into the `cursor` parameter on the next request while retaining the same `sorting` value.
- The `limit` parameter supports values from 1 to 100 and defaults to 20.
- To look up metadata for an individual episode ID returned in this list, use [spreaker/get-episode](get-episode.md).
- Data comes from Spreaker and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/spreaker/list-show-episodes.json`](../../../catalog/models/spreaker/list-show-episodes.json) · Store page: https://www.sandbase.ai/model/spreaker/list-show-episodes
