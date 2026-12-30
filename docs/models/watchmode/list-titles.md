# Watchmode streaming availability List Titles API: pricing, parameters and code examples

`watchmode/list-titles` · data API · Watchmode streaming availability · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/watchmode-streaming-availability.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=watchmode%2Flist-titles#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

'What's on Netflix right now', 'new series on Hulu', 'dramas on Apple TV in the UK'.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=watchmode%2Flist-titles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=watchmode%2Flist-titles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "watchmode/list-titles"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('watchmode/list-titles', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("watchmode/list-titles", {});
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
	result, err := c.Run(ctx, "watchmode/list-titles", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/watchmode/list-titles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `genres` | array |  | Watchmode genre ids (from get_title `genres[].id`, e.g. 7 Drama, 6 Documentary).  |
| `offset` | number |  | Result offset; pass the previous page's `next_offset`.  |
| `regions` | array |  | ISO country codes the offers must belong to (default `["US"]`).  |
| `sort_by` | string |  | Sort by.  |
| `year_low` | number |  | Year low.  |
| `page_size` | number |  | Page size.  |
| `providers` | array |  | Watchmode service ids; the listing keeps titles offered on at least one of them. Empty/omitted means any service.  |
| `year_high` | number |  | Year high.  |
| `title_type` | string |  | Catalogue slice (default `movies`).  |

## Details

This API returns a filtered, paginated catalog of movies or television series available on specific streaming services and regions. Users can filter results by provider IDs, country codes, genres, and release year ranges, and sort by relevance or popularity. Each result item includes title metadata, external IDs (IMDb, TMDb), ratings, and active streaming offer details.

### Use cases

- List movies currently available on Netflix in the United States.
- Filter recent drama series available to stream on Apple TV in the United Kingdom.
- Browse titles offered across multiple streaming platforms like Hulu and Disney+ within a specific year range.
- Build a genre-filtered catalog feed sorted by relevance or popularity.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/watchmode/list-titles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `genres` | array<number> | No | Watchmode genre ids (from get_title `genres[].id`, e.g. 7 Drama, 6 Documentary). |
| `offset` | number | No | Result offset; pass the previous page's `next_offset`. |
| `page_size` | number | No | Page size. |
| `providers` | array<number> | No | Watchmode service ids; the listing keeps titles offered on at least one of them. Empty/omitted means any service. |
| `regions` | array<string> | No | ISO country codes the offers must belong to (default `["US"]`). |
| `sort_by` | string | No | Sort by. |
| `title_type` | string | No | Catalogue slice (default `movies`). |
| `year_high` | number | No | Year high. |
| `year_low` | number | No | Year low. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "next_offset": 25,
  "observed_at_ms": 1798475577116,
  "offset": 0,
  "page_size": 25,
  "providers_filter": [],
  "regions": [
    "US"
  ],
  "results": [
    {
      "combined_title_id": "01901213",
      "episode_count": 0,
      "genres": [
        {
          "id": 3,
          "name": "Animation"
        }
      ],
      "imdb_id": "tt18270542",
      "is_released": true,
      "plot_overview": "In Metropia, a gigantic city in an alternate future as seen from 1939, private eye Raymond Gunn is drawn into a case involving aliens, murder and a multimedi...",
      "poster_url": "https://cdn.watchmode.com/posters/01901213_vpa49c23b603f82348_poster_w342.jpg",
      "providers": [
        {
          "available_episode_count": 0,
          "format": "HD",
          "name": "Netflix",
          "price": null,
          "provider_id": 203,
          "region": "US",
          "season_coverage": null,
          "type": "sub",
          "web_link": "https://www.netflix.com/title/81756797"
        }
      ],
      "release_date": "2026-12-02",
      "release_status": "Released",
      "runtime_minutes": 120,
      "season_count": 0,
      "slug": "ray-gunn-movie",
      "title": "Ray Gunn",
      "tmdb_id": 940009,
      "tmdb_type": "movie",
      "type": "movie",
      "type_label": "Movie",
      "url": "https://www.watchmode.com/movie/ray-gunn-movie",
      "us_rating": "PG",
      "wm_critic_score": 82,
      "wm_rating": 7.6,
      "year": 2026
    }
  ],
  "title_type": "movies"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `next_offset` | Integer offset to pass into the `offset` parameter of the next request to fetch subsequent results. |
| `results[].combined_title_id` | Watchmode unique identifier string for the title. |
| `results[].title` | Display title of the movie or television series. |
| `results[].imdb_id` | IMDb identifier string beginning with `tt`. |
| `results[].tmdb_id` | Numeric The Movie Database (TMDb) identifier. |
| `results[].genres[].name` | Name of the genre associated with the title, such as Animation or Crime. |
| `results[].runtime_minutes` | Total duration of the title in minutes. |
| `results[].providers[].provider_id` | Numeric Watchmode service ID for the streaming platform. |
| `results[].providers[].type` | Access type required by the streaming provider, such as `sub` for subscription. |
| `results[].providers[].web_link` | Direct URL to access or watch the title on the streaming provider's platform. |

### Notes

- Paginate through results by setting the request parameter `offset` to the `next_offset` value returned in the previous response.
- Filter by platform using numeric provider IDs (e.g., 203 for Netflix, 157 for Hulu, 349 for Apple TV), which are also returned in [watchmode/get-availability](get-availability.md).
- The `regions` parameter accepts an array of ISO two-letter country codes and defaults to `["US"]` when omitted.
- For complete metadata including full cast lists and detailed plot descriptions, query [watchmode/get-title](get-title.md) using the `combined_title_id`.
- Data comes from Watchmode streaming availability and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/watchmode/list-titles.json`](../../../catalog/models/watchmode/list-titles.json) · Store page: https://www.sandbase.ai/model/watchmode/list-titles
