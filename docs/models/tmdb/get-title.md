# TMDB Movie and Show Details API: pricing, parameters and code examples

`tmdb/get-title` · data API · TMDB · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tmdb.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tmdb%2Fget-title#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Details of a known movie or show: when it came out, what it is about, who is in it, how it is rated, and whether TMDB shows it as streaming.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tmdb%2Fget-title#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tmdb%2Fget-title#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tmdb/get-title", "media_type": "movie", "tmdb_id": 27205}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tmdb/get-title', {'media_type': 'movie', 'tmdb_id': 27205})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tmdb/get-title", {
  "media_type": "movie",
  "tmdb_id": 27205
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
	result, err := c.Run(ctx, "tmdb/get-title", sandbase.Params{
		"media_type": "movie",
		"tmdb_id": 27205,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tmdb/get-title` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A themoviedb.org movie or TV URL (https://www.themoviedb.org/movie/220-east-of-eden); alternative to media_type + tmdb_id.  |
| `tmdb_id` | number |  | TMDB id of the movie or show.  |
| `media_type` | string |  | Required with tmdb_id when no url is given.  |

## Details

The TMDB Get Title API returns metadata for a single movie or TV show, including cast, crew, ratings, runtime, genres, and streaming availability. It accepts either a TMDB ID alongside the media type or a direct themoviedb.org URL.

### Use cases

- Displaying complete movie or TV show profiles with synopses, cast lists, and poster images.
- Checking current streaming availability and direct watch links for a specific title.
- Retrieving financial performance figures such as production budget and box office revenue.
- Extracting age certification ratings and runtime for media cataloging.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tmdb/get-title" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"media_type": "movie", "tmdb_id": 27205}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `media_type` | string | No | Required with tmdb_id when no url is given. |
| `tmdb_id` | number | No | TMDB id of the movie or show. |
| `url` | string | No | A themoviedb.org movie or TV URL (https://www.themoviedb.org/movie/220-east-of-eden); alternative to media_type + tmdb_id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "backdrop_url": "https://media.themoviedb.org/t/p/w780/8ZTVqvKDQ8emSGUEMjsS4yHAwrp.jpg",
  "budget_usd": 160000000,
  "certification": "PG-13",
  "featured_crew": [
    {
      "jobs": [
        "Director"
      ],
      "name": "Christopher Nolan",
      "person_id": 525,
      "url": "https://www.themoviedb.org/person/525-christopher-nolan"
    }
  ],
  "first_air_date": null,
  "genres": [
    "Action"
  ],
  "homepage": "https://www.warnerbros.com/movies/inception",
  "justwatch_url": "https://www.justwatch.com/us/movie/inception",
  "keywords": [
    "spy"
  ],
  "last_air_date": null,
  "media_type": "movie",
  "networks": [],
  "number_of_episodes": null,
  "observed_at_ms": 1797263137845,
  "original_language": "English",
  "original_title": null,
  "overview": "Cobb, a skilled thief who commits corporate espionage by infiltrating the subconscious of his targets is offered a chance to regain his old life as payment f...",
  "poster_url": "https://media.themoviedb.org/t/p/w500/ljsZTbVsrQSqZgWeep2B1QiDKuh.jpg",
  "release_date": "2010-07-15",
  "revenue_usd": 839030630,
  "runtime_minutes": 148,
  "status": "Released",
  "tagline": "Your mind is the scene of the crime.",
  "title": "Inception",
  "tmdb_id": 27205,
  "top_cast": [
    {
      "character": "Dom Cobb",
      "name": "Leonardo DiCaprio",
      "person_id": 6193,
      "url": "https://www.themoviedb.org/person/6193-leonardo-dicaprio"
    }
  ],
  "type": null,
  "url": "https://www.themoviedb.org/movie/27205-inception",
  "user_score_percent": 84,
  "vote_average": 8.373,
  "vote_count": 41015,
  "watch_summary": {
    "label": "Now Streaming",
    "provider_name": "VIX",
    "watch_url": "https://www.themoviedb.org/movie/27205-inception/watch"
  },
  "year": 2010
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The primary localized display title of the movie or television show. |
| `runtime_minutes` | The total duration of the title in minutes. |
| `vote_average` | The average user rating on a 0 to 10 scale. |
| `budget_usd` | The movie's production budget expressed in US dollars, or null for TV shows. |
| `revenue_usd` | The movie's worldwide box office revenue expressed in US dollars. |
| `top_cast[].name` | The real name of a featured actor. |
| `top_cast[].character` | The role or character played by the actor in the production. |
| `featured_crew[].jobs[]` | The specific crew responsibilities held by the individual, such as Director or Writer. |
| `watch_summary.provider_name` | The name of the streaming platform featured in the availability summary. |

### Notes

- Requests must provide either a valid `url` or both `media_type` and `tmdb_id`.
- Fields specific to television shows, such as `first_air_date`, `last_air_date`, and `number_of_episodes`, return null for movies.
- For full cast and crew listings beyond top-billed members, use [tmdb/get-credits](get-credits.md).
- To retrieve complete platform availability across regions beyond the summary, query [tmdb/get-watch-providers](get-watch-providers.md).
- Data comes from TMDB and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tmdb/get-title.json`](../../../catalog/models/tmdb/get-title.json) · Store page: https://www.sandbase.ai/model/tmdb/get-title
