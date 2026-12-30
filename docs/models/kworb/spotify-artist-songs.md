# Kworb music charts Spotify Artist Songs API: pricing, parameters and code examples

`kworb/spotify-artist-songs` · data API · Kworb music charts · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kworb-music-charts.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kworb%2Fspotify-artist-songs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Artist-level stream totals and the list of an artist's tracks with ids.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kworb%2Fspotify-artist-songs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kworb%2Fspotify-artist-songs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kworb/spotify-artist-songs", "spotify_artist_id": "6RJXSfbIkEMoCJ8GAg2dVO"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kworb/spotify-artist-songs', {'spotify_artist_id': '6RJXSfbIkEMoCJ8GAg2dVO'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kworb/spotify-artist-songs", {
  "spotify_artist_id": "6RJXSfbIkEMoCJ8GAg2dVO"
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
	result, err := c.Run(ctx, "kworb/spotify-artist-songs", sandbase.Params{
		"spotify_artist_id": "6RJXSfbIkEMoCJ8GAg2dVO",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kworb/spotify-artist-songs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Return only the first N songs (page order: total streams descending).  |
| `spotify_artist_id` | string | yes | 22-character Spotify artist id. Pattern: ^[A-Za-z0-9]{22}$.  |

## Details

This API returns an artist's tracked Spotify song catalog alongside lifetime and daily stream totals. It requires a 22-character Spotify artist ID and accepts an optional limit parameter to restrict the number of songs returned. The data includes track-level metrics as well as aggregated stream and song counts categorized by solo, lead, and feature roles.

### Use cases

- Evaluating an artist's cumulative streaming performance split by solo tracks, lead credits, and features.
- Extracting an artist's top-performing tracks ranked by total lifetime streams.
- Monitoring catalog-wide daily streaming velocity for an artist.
- Collecting Spotify track IDs across an artist's discography for downstream catalog analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kworb/spotify-artist-songs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"spotify_artist_id": "6RJXSfbIkEMoCJ8GAg2dVO"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Return only the first N songs (page order: total streams descending). |
| `spotify_artist_id` | string | Yes | 22-character Spotify artist id. Pattern: ^[A-Za-z0-9]{22}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "artist_name": "Victor Leksell",
  "current_charts_url": "https://kworb.net/itunes/artist/victorleksell.html",
  "last_updated": "2026-12-25",
  "observed_at_ms": 1798441194836,
  "songs": [
    {
      "daily_streams": 23623,
      "is_feature": false,
      "rank": 1,
      "spotify_track_id": "4SS4YfDAEQG0fZAe1xfgn3",
      "spotify_url": "https://open.spotify.com/track/4SS4YfDAEQG0fZAe1xfgn3",
      "streams": 244128675,
      "title": "Svag"
    }
  ],
  "source_url": "https://kworb.net/spotify/artist/6RJXSfbIkEMoCJ8GAg2dVO_songs.html",
  "spotify_artist_id": "6RJXSfbIkEMoCJ8GAg2dVO",
  "spotify_url": "https://open.spotify.com/artist/6RJXSfbIkEMoCJ8GAg2dVO",
  "total_songs": 46,
  "totals": {
    "daily_streams": {
      "as_feature": 100210,
      "as_lead": 235200,
      "solo": 185960,
      "total": 335410
    },
    "streams": {
      "as_feature": 350783082,
      "as_lead": 972705532,
      "solo": 870600428,
      "total": 1323488614
    },
    "tracks": {
      "as_feature": 11,
      "as_lead": 35,
      "solo": 31,
      "total": 46
    }
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `artist_name` | The name of the artist as displayed on Spotify. |
| `last_updated` | Date when the stream statistics were last updated, formatted as YYYY-MM-DD. |
| `total_songs` | Total count of tracked tracks associated with the artist. |
| `totals.streams.total` | Total lifetime streams accumulated across all tracked songs. |
| `totals.daily_streams.as_lead` | Streams accumulated over the previous day on tracks where the artist is credited as a lead performer. |
| `songs[].rank` | Position of the track within the artist's catalog, ordered by total streams descending. |
| `songs[].title` | Title of the track. |
| `songs[].spotify_track_id` | Unique 22-character Spotify track identifier. |
| `songs[].streams` | Total lifetime streams recorded for the song. |
| `songs[].daily_streams` | Streams recorded for the song over the previous day. |

### Notes

- The spotify_artist_id parameter must be a 22-character alphanumeric string; valid IDs can be gathered from [kworb/spotify-country-chart](spotify-country-chart.md) or [kworb/spotify-track-history](spotify-track-history.md).
- Use the optional limit parameter to restrict the number of items returned in the songs array, which defaults to returning all tracked songs ordered by streams descending.
- Smaller artists without dedicated catalog tracking on kworb.net will return a not_found error.
- Data comes from Kworb music charts and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kworb/spotify-artist-songs.json`](../../../catalog/models/kworb/spotify-artist-songs.json) · Store page: https://www.sandbase.ai/model/kworb/spotify-artist-songs
