# Watchmode streaming availability Get Episodes API: pricing, parameters and code examples

`watchmode/get-episodes` · data API · Watchmode streaming availability · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/watchmode-streaming-availability.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=watchmode%2Fget-episodes#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After get_title on a series, to list episodes and tell which are already out and on which service.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=watchmode%2Fget-episodes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=watchmode%2Fget-episodes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "watchmode/get-episodes", "combined_title_id": "03230017"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('watchmode/get-episodes', {'combined_title_id': '03230017'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("watchmode/get-episodes", {
  "combined_title_id": "03230017"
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
	result, err := c.Run(ctx, "watchmode/get-episodes", sandbase.Params{
		"combined_title_id": "03230017",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/watchmode/get-episodes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `include_sources` | boolean |  | Attach each episode's current-region offers (default true).  |
| `include_unaired` | boolean |  | Include episodes that have not aired yet (default true).  |
| `combined_title_id` | string | yes | Watchmode combined title id: a two-digit type prefix (01 movie, 02 short film, 03 tv series/miniseries, 05 older tv) followed by the numeric title id, e.g. `03230017` (East of Eden, 2026) or `01114299` (East of Eden,…  |

## Details

This API returns the full list of seasons and episodes for a TV series or miniseries, including air dates, synopses, external database IDs, and thumbnail URLs. It requires a Watchmode combined title ID and accepts flags to toggle streaming providers and unaired episodes. Supplying a movie ID yields empty season and episode arrays.

### Use cases

- Displaying an episode guide with titles, overviews, and air dates for a specific television series.
- Checking which streaming services currently host specific individual episodes of a show.
- Tracking upcoming release dates for unreleased or currently airing television seasons.
- Linking local episode records to external identifiers like TMDB IDs and IMDb IDs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/watchmode/get-episodes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"combined_title_id": "03230017"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `combined_title_id` | string | Yes | Watchmode combined title id: a two-digit type prefix (01 movie, 02 short film, 03 tv series/miniseries, 05 older tv) followed by the numeric title id, e.g. `03230017` (East of Eden, 2026) or `01114299` (East of Eden, 1955). Returned by search_titles and list_titles; also the poster filename prefix on cdn.watchmode.com. Pattern: ^[0-9]{3,12}$. |
| `include_sources` | boolean | No | Attach each episode's current-region offers (default true). |
| `include_unaired` | boolean | No | Include episodes that have not aired yet (default true). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "aired_episode_count": 7,
  "combined_title_id": "03230017",
  "episode_count": 7,
  "episodes": [
    {
      "aired": true,
      "episode": 1,
      "episode_id": 8326567,
      "imdb_id": null,
      "imdb_rating": null,
      "overview": "Torn apart by a domineering father, brothers Adam and Charles Trask are forced into opposing paths to adulthood — one far away, one close to home.",
      "providers": [
        {
          "available_episode_count": 0,
          "format": "4K",
          "name": "Netflix",
          "price": null,
          "provider_id": 203,
          "region": "US",
          "season_coverage": null,
          "type": "sub",
          "web_link": "https://www.netflix.com/title/81611854"
        }
      ],
      "release_date": "2026-10-01",
      "runtime_minutes": null,
      "season": 1,
      "thumbnail_url": "https://cdn.watchmode.com/episode_thumbnails/038326567_thumb_208.jpg",
      "title": "Brothers",
      "tmdb_id": 5445996,
      "wm_rating": null
    }
  ],
  "include_sources": true,
  "include_unaired": true,
  "observed_at_ms": 1798475576654,
  "season_count": 1,
  "seasons": [
    {
      "air_date": "2026-10-01",
      "aired": true,
      "episode_count": 7,
      "name": "Limited Series",
      "overview": null,
      "season_id": 200619,
      "season_number": 1,
      "tmdb_id": 400373,
      "wm_rating": null
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `combined_title_id` | The queried title identifier consisting of a two-digit type prefix and numeric ID. |
| `aired_episode_count` | The total number of episodes in the series that have already reached their release date. |
| `episode_count` | The total count of episodes returned in the response, including unreleased ones if enabled. |
| `seasons[].season_number` | The sequential number of the season within the television series. |
| `episodes[].episode` | The sequential episode number within its corresponding season. |
| `episodes[].release_date` | The original broadcast or release date formatted as YYYY-MM-DD. |
| `episodes[].providers[].name` | The brand name of the streaming platform offering this episode in the active region. |
| `episodes[].providers[].web_link` | The direct web URL to watch or access the title on the provider's platform. |
| `episodes[].thumbnail_url` | The public HTTPS image URL for the episode's preview still image. |

### Notes

- Obtain the required `combined_title_id` by first querying [watchmode/search-titles](search-titles.md) or [watchmode/get-title](get-title.md).
- The `combined_title_id` string requires a numeric prefix indicating type: `03` for series/miniseries and `05` for older TV productions.
- Providing a movie ID (`01`) returns empty lists for both `seasons` and `episodes`, while invalid IDs return a not found response.
- Data comes from Watchmode streaming availability and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/watchmode/get-episodes.json`](../../../catalog/models/watchmode/get-episodes.json) · Store page: https://www.sandbase.ai/model/watchmode/get-episodes
