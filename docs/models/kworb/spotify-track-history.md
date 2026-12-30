# Kworb music charts Spotify Track History API: pricing, parameters and code examples

`kworb/spotify-track-history` · data API · Kworb music charts · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kworb-music-charts.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kworb%2Fspotify-track-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Answer 'how did this track chart in country X between two dates'.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kworb%2Fspotify-track-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kworb%2Fspotify-track-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kworb/spotify-track-history", "spotify_track_id": "4SS4YfDAEQG0fZAe1xfgn3"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kworb/spotify-track-history', {'spotify_track_id': '4SS4YfDAEQG0fZAe1xfgn3'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kworb/spotify-track-history", {
  "spotify_track_id": "4SS4YfDAEQG0fZAe1xfgn3"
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
	result, err := c.Run(ctx, "kworb/spotify-track-history", sandbase.Params{
		"spotify_track_id": "4SS4YfDAEQG0fZAe1xfgn3",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kworb/spotify-track-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `to` | string |  | Keep observations on or before this date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `from` | string |  | Keep observations on or after this date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `period` | string |  | Period.  |
| `country` | string |  | Keep only this country's column (lowercase code or `global`). Pattern: ^([a-z]{2}\|global)$.  |
| `spotify_track_id` | string | yes | 22-character Spotify track id. Pattern: ^[A-Za-z0-9]{22}$.  |

## Details

This endpoint returns the historical daily and weekly Spotify chart performance for a single track across all countries where it has charted. Each response includes dated positions and stream counts alongside market-level peak positions and cumulative stream totals. A 22-character Spotify track ID is required, with optional parameters to filter by country code, date range, or chart period.

### Use cases

- Track the day-by-day chart trajectory and streaming numbers of a song across multiple countries.
- Identify a track's peak chart position and highest single-day or single-week stream counts per country.
- Analyze a track's streaming performance within a bounded campaign window using date filters.
- Retrieve cumulative charted Spotify streams across global and regional markets for royalty and performance tracking.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kworb/spotify-track-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"spotify_track_id": "4SS4YfDAEQG0fZAe1xfgn3"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | Keep only this country's column (lowercase code or `global`). Pattern: ^([a-z]{2}/global)$. |
| `from` | string | No | Keep observations on or after this date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `period` | string | No | Period. |
| `spotify_track_id` | string | Yes | 22-character Spotify track id. Pattern: ^[A-Za-z0-9]{22}$. |
| `to` | string | No | Keep observations on or before this date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "artist": {
    "kworb_url": "https://kworb.net/spotify/artist/6RJXSfbIkEMoCJ8GAg2dVO.html",
    "name": "Victor Leksell",
    "spotify_artist_id": "6RJXSfbIkEMoCJ8GAg2dVO"
  },
  "countries": [
    "se"
  ],
  "daily": {
    "observations": [
      {
        "country": "se",
        "date": "2026-11-01",
        "position": 87,
        "streams": 18220
      }
    ],
    "totals": [
      {
        "country": "se",
        "peak_position": 1,
        "peak_streams": 616916,
        "total_streams": 139117806
      }
    ]
  },
  "filters": {
    "country": null,
    "from": null,
    "period": "both",
    "to": null
  },
  "observed_at_ms": 1798441197593,
  "source_url": "https://kworb.net/spotify/track/4SS4YfDAEQG0fZAe1xfgn3.html",
  "spotify_track_id": "4SS4YfDAEQG0fZAe1xfgn3",
  "spotify_url": "https://open.spotify.com/track/4SS4YfDAEQG0fZAe1xfgn3",
  "title": "Svag",
  "weekly": {
    "observations": [
      {
        "country": "se",
        "date": "2020-01-23",
        "position": 1,
        "streams": 4415760
      }
    ],
    "totals": [
      {
        "country": "se",
        "peak_position": 1,
        "peak_streams": 4415760,
        "total_streams": 141717458
      }
    ]
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `artist.name` | The primary artist name credited on the track. |
| `artist.spotify_artist_id` | The 22-character Spotify unique identifier for the artist. |
| `countries[]` | List of lowercase two-letter country codes where the track has charted. |
| `daily.observations[].date` | The daily chart observation date in YYYY-MM-DD format. |
| `daily.observations[].position` | The chart rank of the track in that country on the given day. |
| `daily.observations[].streams` | The number of Spotify streams registered on that specific day. |
| `daily.totals[].peak_position` | The best daily chart position the track achieved in the specified country. |
| `daily.totals[].total_streams` | The cumulative sum of daily charted streams recorded for the track in that country. |
| `weekly.observations[].streams` | Total Spotify streams recorded for the track over the chart week ending on the observation date. |
| `observed_at_ms` | Unix timestamp in milliseconds when the track data was recorded. |

### Notes

- Track identifiers must be 22-character alphanumeric Spotify track IDs, which can be acquired from [kworb/spotify-country-chart](spotify-country-chart.md) or [kworb/spotify-artist-songs](spotify-artist-songs.md).
- Date parameters `from` and `to` require strict `YYYY-MM-DD` formatting to narrow the range of daily and weekly observations.
- The `country` filter restricts output to a single territory using either a two-letter lowercase country code (such as `se`) or `global`.
- Data comes from Kworb music charts and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kworb/spotify-track-history.json`](../../../catalog/models/kworb/spotify-track-history.json) · Store page: https://www.sandbase.ai/model/kworb/spotify-track-history
