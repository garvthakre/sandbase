# Letterboxd Film API: pricing, parameters and code examples

`letterboxd/film` · data API · Letterboxd · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/letterboxd.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=letterboxd%2Ffilm#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pass a Letterboxd film URL or boxd.it link (`url`), a slug (`slug`), a boxd.it id (`lid`), a TMDB id (`tmdb_id`) or an IMDb id (`imdb_id`); exactly one.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=letterboxd%2Ffilm#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=letterboxd%2Ffilm#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "letterboxd/film", "slug": "parasite-2019"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('letterboxd/film', {'slug': 'parasite-2019'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("letterboxd/film", {
  "slug": "parasite-2019"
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
	result, err := c.Run(ctx, "letterboxd/film", sandbase.Params{
		"slug": "parasite-2019",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/letterboxd/film` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lid` | string |  | Letterboxd short id, the path of a boxd.it link (case-sensitive). Pattern: ^[A-Za-z0-9]+$.  |
| `url` | string |  | Letterboxd film page URL (https://letterboxd.com/film/<slug>/...) or boxd.it short link (https://boxd.it/<lid>). Pattern: ^https?://(www\.)?(letterboxd\.com/film/[a-z0-9-]+\|boxd\.it/[A-Za-z0-9]+).  |
| `slug` | string |  | Film slug from the URL path, e.g. parasite-2019 (the year suffix is part of the slug when Letterboxd uses one). A bare title slug such as parasite or sentimental-value belongs to whichever film took that slug first,…  |
| `imdb_id` | string |  | IMDb title id; resolved through letterboxd.com/imdb/<id>/. Pattern: ^tt[0-9]+$.  |
| `tmdb_id` | string |  | TMDB movie id; resolved through letterboxd.com/tmdb/<id>/. Pattern: ^[0-9]+$.  |

## Details

This API returns metadata, credits, release schedules, and community ratings for a single film on Letterboxd. It requires exactly one identifier parameter: a Letterboxd page URL or boxd.it link, a film slug, a boxd.it short ID, a TMDB ID, or an IMDb ID. The returned data includes core identifiers, cast and crew lists, external database IDs, and weighted average ratings.

### Use cases

- Map an external IMDb or TMDB title ID to its canonical Letterboxd slug, ID, and short URL.
- Display Letterboxd average ratings, rating totals, and review counts inside a media catalog or dashboard.
- Retrieve complete cast and crew credits grouped by specific production roles for a film.
- Inspect theatrical release dates, festival premieres, and age certifications by country.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/letterboxd/film" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "parasite-2019"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `imdb_id` | string | No | IMDb title id; resolved through letterboxd.com/imdb/<id>/. Pattern: ^tt[0-9]+$. |
| `lid` | string | No | Letterboxd short id, the path of a boxd.it link (case-sensitive). Pattern: ^[A-Za-z0-9]+$. |
| `slug` | string | No | Film slug from the URL path, e.g. parasite-2019 (the year suffix is part of the slug when Letterboxd uses one). A bare title slug such as parasite or sentimental-value belongs to whichever film took that slug first, often an older film with the same title; when the slug is not known from a Letterboxd URL, pass tmdb_id or imdb_id, or take the slug from search_films, and confirm name and year in the output. Pattern: ^[a-z0-9-]+$. |
| `tmdb_id` | string | No | TMDB movie id; resolved through letterboxd.com/tmdb/<id>/. Pattern: ^[0-9]+$. |
| `url` | string | No | Letterboxd film page URL (https://letterboxd.com/film/<slug>/...) or boxd.it short link (https://boxd.it/<lid>). Pattern: ^https?://(www\.)?(letterboxd\.com/film/[a-z0-9-]+/boxd\.it/[A-Za-z0-9]+). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "alternative_titles": [
    "パラサイト 半地下の家族：2019"
  ],
  "cast": [
    {
      "name": "Song Kang-ho",
      "url": "https://letterboxd.com/actor/song-kang-ho/"
    }
  ],
  "countries": [
    "South Korea"
  ],
  "crew": [
    {
      "name": "Bong Joon Ho",
      "role": "Director",
      "url": "https://letterboxd.com/director/bong-joon-ho/"
    }
  ],
  "description": "All unemployed, Ki-taek's family takes peculiar interest in the wealthy and glamorous Parks for their livelihood until they get entangled in an unexpected in...",
  "directors": [
    {
      "name": "Bong Joon Ho",
      "url": "https://letterboxd.com/director/bong-joon-ho/"
    }
  ],
  "film_id": "426406",
  "genres": [
    "Thriller"
  ],
  "imdb_id": "tt6751668",
  "languages": [
    "en"
  ],
  "lid": "hTha",
  "name": "Parasite",
  "observed_at_ms": 1798478111844,
  "poster_url": "https://a.ltrbxd.com/resized/film-poster/4/2/6/4/0/6/426406-parasite-0-600-0-900-crop.jpg?v=8f5653f710",
  "rating": {
    "average": 4.51,
    "best": 5,
    "count": 6181521,
    "review_count": 834890,
    "worst": 0.5
  },
  "release_date": "2019-05-21",
  "release_date_type": "Premiere",
  "releases": [
    {
      "countries": [
        {
          "certification": null,
          "country": "France",
          "note": "Cannes Film Festival"
        }
      ],
      "date": "2019-05-21",
      "type": "Premiere"
    }
  ],
  "runtime_minutes": 133,
  "short_url": "https://boxd.it/hTha",
  "similar_films": [
    {
      "film_id": "565952",
      "lid": "nKiA",
      "name": "No Other Choice",
      "slug": "no-other-choice-2025",
      "url": "https://letterboxd.com/film/no-other-choice-2025/",
      "year": 2025
    }
  ],
  "slug": "parasite-2019",
  "studios": [
    {
      "name": "Barunson E&A",
      "url": "https://letterboxd.com/studio/barunson-ea/"
    }
  ],
  "tagline": "Act like you own the place.",
  "tmdb_id": "496243",
  "url": "https://letterboxd.com/film/parasite-2019/",
  "year": 2019
}
```

### Response fields

| Field | Meaning |
|---|---|
| `film_id` | The internal numeric identifier assigned to the film by Letterboxd. |
| `rating.average` | The weighted average user score on a scale from 0.5 to 5.0, or null if not yet rated. |
| `rating.count` | The total number of member ratings recorded for the film. |
| `runtime_minutes` | The runtime of the film measured in minutes. |
| `releases[].countries[].certification` | The age rating or content classification assigned to the release in the specified country, or null if uncertified. |
| `similar_films[].slug` | The URL slug for a film recommended in the Similar Films section. |
| `crew[].role` | The specific production credit or job title held by the crew member, such as Director or Producers. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the film data was fetched. |

### Notes

- Supply exactly one parameter among url, slug, lid, tmdb_id, or imdb_id per request.
- When using slug without a known URL, verify the returned name and year or query [letterboxd/search-films](search-films.md), as un-suffixed slugs default to the earliest film registered with that title.
- For rating histograms and watch, list, or like counters, query [letterboxd/film-ratings](film-ratings.md), or use [letterboxd/ratings-bulk](ratings-bulk.md) to query ratings across multiple films at once.
- Data comes from Letterboxd and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/letterboxd/film.json`](../../../catalog/models/letterboxd/film.json) · Store page: https://www.sandbase.ai/model/letterboxd/film
