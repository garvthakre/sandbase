# Kworb music charts Spotify Country Chart API: pricing, parameters and code examples

`kworb/spotify-country-chart` · data API · Kworb music charts · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kworb-music-charts.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kworb%2Fspotify-country-chart#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here for chart ranks and artists in a market.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kworb%2Fspotify-country-chart#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kworb%2Fspotify-country-chart#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kworb/spotify-country-chart", "country": "se"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kworb/spotify-country-chart', {'country': 'se'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kworb/spotify-country-chart", {
  "country": "se"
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
	result, err := c.Run(ctx, "kworb/spotify-country-chart", sandbase.Params{
		"country": "se",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kworb/spotify-country-chart` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows to return from the 200-row chart (client-side slice; the page has no pagination).  |
| `offset` | number |  | Zero-based row offset into the chart; pass the previous call's next_cursor as an integer.  |
| `period` | string |  | Period.  |
| `country` | string | yes | Lowercase ISO-3166 alpha-2 code as kworb uses it (se, us, gb, de ...) or `global`. Spotify uses `gb`, not `uk`. Pattern: ^([a-z]{2}\|global)$.  |

## Details

This endpoint returns the Spotify top-200 chart for a specified country or global market across daily or weekly periods. It provides current ranks, movement, stream counts, peak statistics, and Spotify identifiers for both tracks and artists. Requests require a country code and accept optional parameters for period selection and row pagination.

### Use cases

- Track the top-performing songs and their daily stream volumes in a specific regional market.
- Identify market movers by monitoring rank position changes and daily stream deltas.
- Extract Spotify track and artist IDs from current chart entries for deeper catalog lookups.
- Analyze long-term chart durability by evaluating days on chart and historical peak placements.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kworb/spotify-country-chart" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"country": "se"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | Yes | Lowercase ISO-3166 alpha-2 code as kworb uses it (se, us, gb, de ...) or `global`. Spotify uses `gb`, not `uk`. Pattern: ^([a-z]{2}/global)$. |
| `limit` | number | No | Rows to return from the 200-row chart (client-side slice; the page has no pagination). |
| `offset` | number | No | Zero-based row offset into the chart; pass the previous call's next_cursor as an integer. |
| `period` | string | No | Period. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chart_date": "2026-12-26",
  "country": "se",
  "country_name": "Sweden",
  "entries": [
    {
      "artist": {
        "kworb_url": "https://kworb.net/spotify/artist/73nQT8Arf05XV666SlvrVQ.html",
        "name": "Humlan Djojj",
        "spotify_artist_id": "73nQT8Arf05XV666SlvrVQ",
        "spotify_url": "https://open.spotify.com/artist/73nQT8Arf05XV666SlvrVQ"
      },
      "change": "+2",
      "change_positions": 2,
      "features": [
        {
          "kworb_url": "https://kworb.net/spotify/artist/42OtrLDsfIE3pD915uvaju.html",
          "name": "Josefine Götestam",
          "spotify_artist_id": "42OtrLDsfIE3pD915uvaju",
          "spotify_url": "https://open.spotify.com/artist/42OtrLDsfIE3pD915uvaju"
        }
      ],
      "peak": 1,
      "periods_on_chart": 1917,
      "position": 1,
      "streams": 112114,
      "streams_7day": 770490,
      "streams_7day_change": 4924,
      "streams_change": 3424,
      "times_at_peak": 141,
      "total_streams": 145058421,
      "track": {
        "kworb_url": "https://kworb.net/spotify/track/0j2JcSeuF8ElJTrC8g6493.html",
        "spotify_track_id": "0j2JcSeuF8ElJTrC8g6493",
        "spotify_url": "https://open.spotify.com/track/0j2JcSeuF8ElJTrC8g6493",
        "title": "Djurens vaggvisa"
      }
    }
  ],
  "next_cursor": null,
  "observed_at_ms": 1798441195911,
  "offset": 0,
  "period": "daily",
  "service": "spotify",
  "source_url": "https://kworb.net/spotify/country/se_daily.html",
  "total_entries": 200
}
```

### Response fields

| Field | Meaning |
|---|---|
| `chart_date` | The date of the published chart in YYYY-MM-DD format, which typically lags the current date by one to two days. |
| `country` | The two-letter ISO-3166 alpha-2 country code or the literal string 'global'. |
| `entries[].position` | The 1-based rank of the track on the chart for the specified period. |
| `entries[].change_positions` | The signed integer difference in chart positions compared to the previous period. |
| `entries[].streams` | The total number of streams recorded for the track during the chart period. |
| `entries[].streams_change` | The net difference in stream count compared to the previous period. |
| `entries[].periods_on_chart` | The cumulative number of periods (days or weeks) the track has remained on the chart. |
| `entries[].artist.spotify_artist_id` | The unique Spotify identifier string for the primary artist. |
| `entries[].track.spotify_track_id` | The unique Spotify identifier string for the track. |
| `next_cursor` | The integer offset to pass in subsequent requests for pagination, or null if all available entries have been returned. |

### Notes

- Use lowercase ISO-3166 alpha-2 codes (e.g., 'se', 'us', 'gb') or 'global' for the country parameter; note that the United Kingdom uses 'gb' rather than 'uk'.
- Pagination is controlled via 'limit' and 'offset' to slice the fixed 200-row chart; pass 'next_cursor' directly as the 'offset' parameter for subsequent pages.
- To look up historical chart trajectories for a specific song, use [kworb/spotify-track-history](spotify-track-history.md), or view an artist's full streaming catalog using [kworb/spotify-artist-songs](spotify-artist-songs.md).
- Data comes from Kworb music charts and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kworb/spotify-country-chart.json`](../../../catalog/models/kworb/spotify-country-chart.json) · Store page: https://www.sandbase.ai/model/kworb/spotify-country-chart
