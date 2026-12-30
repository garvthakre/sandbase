# Watchmode streaming availability Get Title API: pricing, parameters and code examples

`watchmode/get-title` · data API · Watchmode streaming availability · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/watchmode-streaming-availability.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=watchmode%2Fget-title#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_titles, to answer 'where can I stream it, who is in it, is it out yet' in one call.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=watchmode%2Fget-title#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=watchmode%2Fget-title#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "watchmode/get-title", "combined_title_id": "03230017"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('watchmode/get-title', {'combined_title_id': '03230017'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("watchmode/get-title", {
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
	result, err := c.Run(ctx, "watchmode/get-title", sandbase.Params{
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

Same call via the path form: `POST /v1/api/watchmode/get-title` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `combined_title_id` | string | yes | Watchmode combined title id: a two-digit type prefix (01 movie, 02 short film, 03 tv series/miniseries, 05 older tv) followed by the numeric title id, e.g. `03230017` (East of Eden, 2026) or `01114299` (East of Eden,…  |

## Details

This endpoint returns complete metadata and streaming options for a single movie or TV show. It provides external database identifiers, cast and crew credits, genres, ratings, trailers, and similar titles, along with US streaming providers and international availability. Requests require a single combined title identifier.

### Use cases

- Build a detailed title view showing plot summaries, poster art, cast lists, and trailers.
- Display US streaming options organized by subscription, rental, purchase, and free access.
- Map Watchmode entries to external identifiers such as IMDb IDs or TMDB IDs.
- Check release status and track international provider coverage across different regions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/watchmode/get-title" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"combined_title_id": "03230017"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `combined_title_id` | string | Yes | Watchmode combined title id: a two-digit type prefix (01 movie, 02 short film, 03 tv series/miniseries, 05 older tv) followed by the numeric title id, e.g. `03230017` (East of Eden, 2026) or `01114299` (East of Eden, 1955). Returned by search_titles and list_titles; also the poster filename prefix on cdn.watchmode.com. Pattern: ^[0-9]{3,12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cast": [
    {
      "episode_count": 0,
      "headshot_url": "https://cdn.watchmode.com/profiles/075307531_profile_185.jpg",
      "job_type": "Actress",
      "name": "Florence Pugh",
      "person_id": 5307531,
      "roles": "Cathy Ames",
      "slug": "florence-pugh",
      "url": "https://www.watchmode.com/people/florence-pugh"
    }
  ],
  "combined_title_id": "03230017",
  "content_ratings": [
    {
      "country": "AR",
      "rating": "SAM 16"
    }
  ],
  "creators": [
    {
      "name": "Zoe Kazan",
      "person_id": 1996224,
      "slug": "zoe-kazan",
      "url": "https://www.watchmode.com/people/zoe-kazan"
    }
  ],
  "current_region": "US",
  "directors": [
    {
      "name": "Garth Davis",
      "person_id": 312746,
      "slug": "garth-davis",
      "url": "https://www.watchmode.com/people/garth-davis"
    }
  ],
  "end_year": 2026,
  "episode_count": 7,
  "genres": [
    {
      "id": 7,
      "name": "Drama"
    }
  ],
  "groups": [
    {
      "providers": [
        {
          "available_episode_count": 7,
          "format": "4K",
          "name": "Netflix",
          "price": null,
          "provider_id": 203,
          "region": "US",
          "season_coverage": {
            "available_episode_count": 7,
            "available_seasons": [
              1
            ],
            "status": "full",
            "total_episode_count": 7
          },
          "type": "sub",
          "web_link": "https://www.netflix.com/title/81611854"
        }
      ],
      "title": "Subscription",
      "type": "subscription"
    }
  ],
  "imdb_id": "tt21097264",
  "is_released": true,
  "language": "English",
  "latest_season_date": "2026-10-01",
  "networks": "Netflix",
  "next_season_date": null,
  "no_providers_message": null,
  "observed_at_ms": 1798475576834,
  "original_language": "en",
  "original_title": "East of Eden",
  "plot_overview": "In the early 1900s, a fiercely independent woman drives a wedge between two brothers, setting off a family saga that spans two generations.",
  "poster_url": "https://cdn.watchmode.com/posters/03230017_vp38eafe1228d7c2b9_poster_w342.jpg",
  "providers": [
    {
      "available_episode_count": 7,
      "format": "HD",
      "name": "Netflix",
      "price": null,
      "provider_id": 203,
      "region": "AU",
      "season_coverage": {
        "available_episode_count": 7,
        "available_seasons": [
          1
        ],
        "status": "full",
        "total_episode_count": 7
      },
      "type": "sub",
      "web_link": "https://www.netflix.com/title/81611854"
    }
  ],
  "regions": [
    "AE"
  ],
  "release_date": "2026-10-01",
  "release_status": "Ended",
  "released_episode_count": 7,
  "runtime_minutes": null,
  "season_count": 1,
  "similar_titles": [
    {
      "combined_title_id": "03171198",
      "release_date": "2022-03-24",
      "slug": "pachinko",
      "title": "Pachinko",
      "type": "tv_series",
      "url": "https://www.watchmode.com/tv/pachinko",
      "wm_rating": 8.2
    }
  ],
  "slug": "east-of-eden-netflix",
  "title": "East of Eden",
  "tmdb_id": 258165,
  "tmdb_type": "tv",
  "trailer_youtube_id": "M9NWvGZViCg",
  "type": "tv_miniseries",
  "type_label": "Limited Series",
  "upcoming_streaming_release": null,
  "url": "https://www.watchmode.com/tv/east-of-eden-netflix",
  "us_rating": "TV-MA"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `combined_title_id` | Watchmode identifier combining a two-digit type prefix with the numeric title ID. |
| `imdb_id` | Standard IMDb title identifier starting with 'tt'. |
| `cast[].name` | Full name of a credited cast member. |
| `groups[].type` | Access category for the streaming offer group, such as subscription, purchase, or rent. |
| `groups[].providers[].web_link` | Direct URL to access or stream the title on the provider's platform. |
| `providers[].region` | Two-letter ISO country code for the region where the streaming provider offer is active. |
| `release_status` | Current production or airing status of the title, such as Ended. |
| `trailer_youtube_id` | YouTube video ID for the title's official video trailer. |
| `similar_titles[].combined_title_id` | Combined title ID for a recommended or similar title. |

### Notes

- The combined_title_id must be a numeric string between 3 and 12 digits, typically obtained from [watchmode/search-titles](search-titles.md) or [watchmode/list-titles](list-titles.md).
- Invalid or unrecognized identifiers return a not_found error.
- If you only require streaming platform links without cast, crew, or metadata, use [watchmode/get-availability](get-availability.md).
- To view season-by-season episode breakdowns and air dates, use [watchmode/get-episodes](get-episodes.md).
- Data comes from Watchmode streaming availability and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/watchmode/get-title.json`](../../../catalog/models/watchmode/get-title.json) · Store page: https://www.sandbase.ai/model/watchmode/get-title
