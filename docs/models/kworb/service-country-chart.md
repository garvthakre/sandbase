# Kworb music charts Service Country Chart API: pricing, parameters and code examples

`kworb/service-country-chart` · data API · Kworb music charts · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kworb-music-charts.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kworb%2Fservice-country-chart#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Non-Spotify chart ranks for a market.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kworb%2Fservice-country-chart#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kworb%2Fservice-country-chart#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kworb/service-country-chart", "country": "se", "service": "apple_music_songs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kworb/service-country-chart', {'country': 'se', 'service': 'apple_music_songs'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kworb/service-country-chart", {
  "country": "se",
  "service": "apple_music_songs"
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
	result, err := c.Run(ctx, "kworb/service-country-chart", sandbase.Params{
		"country": "se",
		"service": "apple_music_songs",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kworb/service-country-chart` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `offset` | number |  | Offset.  |
| `country` | string | yes | Lowercase country code as kworb uses it for these services (uk, not gb) or `ww` for worldwide (Shazam, Deezer). Pattern: ^([a-z]{2}\|ww)$.  |
| `service` | string | yes | Service.  |

## Details

Returns current song or album chart rankings for a specific country and streaming service as republished by Kworb. It covers platforms such as Apple Music, iTunes, Shazam, Deezer, and TikTok. Requests require a target service name and a lowercase two-letter country code or 'ww' for worldwide charts.

### Use cases

- Tracking Apple Music or iTunes song and album rankings in a specific country.
- Monitoring Shazam and Deezer charts globally or across regional markets.
- Checking day-to-day rank movements and position changes outside of Spotify.
- Historical inspection of frozen TikTok charts from 2023.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kworb/service-country-chart" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"country": "se", "service": "apple_music_songs"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | Yes | Lowercase country code as kworb uses it for these services (uk, not gb) or `ww` for worldwide (Shazam, Deezer). Pattern: ^([a-z]{2}/ww)$. |
| `limit` | number | No | Limit. |
| `offset` | number | No | Offset. |
| `service` | string | Yes | Service. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chart_title": "Sweden Apple Music Top Songs",
  "country": "se",
  "entries": [
    {
      "artist": "Mariah Carey",
      "artist_title": "Mariah Carey - All I Want for Christmas Is You",
      "change": "=",
      "change_positions": 0,
      "position": 1,
      "title": "All I Want for Christmas Is You"
    }
  ],
  "next_cursor": null,
  "observed_at_ms": 1798441195094,
  "offset": 0,
  "service": "apple_music_songs",
  "source_url": "https://kworb.net/charts/apple_s/se.html",
  "total_entries": 200,
  "updated_text": "01:10 EST"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `chart_title` | Human-readable label identifying the service, country, and chart type. |
| `country` | Two-letter lowercase country code or 'ww' for worldwide. |
| `entries[].position` | Current numerical ranking on the chart, starting at 1. |
| `entries[].artist` | Name of the artist or performers credited on the release. |
| `entries[].title` | Title of the song or album. |
| `entries[].change` | Visual indicator of chart movement, such as '=' for no change. |
| `entries[].change_positions` | Integer showing the number of positions gained or lost since the prior update. |
| `observed_at_ms` | Unix timestamp in milliseconds when the chart data was fetched. |
| `total_entries` | Total count of chart positions available for this country and service. |
| `updated_text` | Text timestamp indicating when the source last refreshed the chart. |

### Notes

- Country codes must be lowercase two-letter abbreviations (use 'uk', not 'gb') or 'ww' for worldwide charts where supported.
- These services do not provide external track or artist IDs on Kworb; releases are identified only by artist and title strings.
- TikTok charts have not been refreshed since 2023.
- Use [kworb/charts-overview](charts-overview.md) to discover which services and countries currently have available charts.
- Data comes from Kworb music charts and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kworb/service-country-chart.json`](../../../catalog/models/kworb/service-country-chart.json) · Store page: https://www.sandbase.ai/model/kworb/service-country-chart
