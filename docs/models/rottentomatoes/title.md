# Rotten Tomatoes Title API: pricing, parameters and code examples

`rottentomatoes/title` · data API · Rotten Tomatoes · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/rotten-tomatoes.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rottentomatoes%2Ftitle#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pass a rottentomatoes.com URL (url) or a site path from search or browse (path).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rottentomatoes%2Ftitle#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rottentomatoes%2Ftitle#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rottentomatoes/title", "path": "m/dune_part_two"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rottentomatoes/title', {'path': 'm/dune_part_two'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rottentomatoes/title", {
  "path": "m/dune_part_two"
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
	result, err := c.Run(ctx, "rottentomatoes/title", sandbase.Params{
		"path": "m/dune_part_two",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rottentomatoes/title` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A rottentomatoes.com movie, TV series or TV season URL; sub-pages such as /reviews or /cast-and-crew resolve to their title. Pattern: ^https?://(www\.)?rottentomatoes\.com/(m\|tv)/.  |
| `path` | string |  | Site path of the title: m/<slug> for a movie, tv/<slug> for a TV series, tv/<slug>/s01 for a TV season. search, browse and title return it as path. Pattern: ^/?(m\|tv)/[a-z0-9_-]+(/s[0-9]{2,3}(\.[1-9][0-9]*)?)?/?$.  |

## Details

The Rotten Tomatoes Title API returns complete metadata and review metrics for a single movie, TV series, or specific TV season. It provides Tomatometer and Popcornmeter scores, critic and audience consensus statements, release dates, box office metrics, cast and crew details, and streaming availability links. Requests accept either a full Rotten Tomatoes URL or a site path identifier.

### Use cases

- Display critic and verified audience review scores alongside their consensus summaries on a media catalog page.
- Identify streaming providers and direct playback links for a specific movie or TV season.
- Extract structured cast, crew, and director information for filmography databases.
- Track domestic box office gross and theatrical release windows for modern film releases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rottentomatoes/title" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "m/dune_part_two"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | No | Site path of the title: m/<slug> for a movie, tv/<slug> for a TV series, tv/<slug>/s01 for a TV season. search, browse and title return it as path. Pattern: ^/?(m/tv)/[a-z0-9_-]+(/s[0-9]{2,3}(\.[1-9][0-9]*)?)?/?$. |
| `url` | string | No | A rottentomatoes.com movie, TV series or TV season URL; sub-pages such as /reviews or /cast-and-crew resolve to their title. Pattern: ^https?://(www\.)?rottentomatoes\.com/(m/tv)/. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "audience_consensus": "Dune: Part Two is nearly three hours of exceptional sci-fi spectacle that needs to be seen on the biggest screen possible.",
  "box_office_gross_usa": "$282.0M",
  "cast_and_crew": [
    {
      "name": "Timothée Chalamet",
      "role": "Paul Atreides",
      "url": "https://www.rottentomatoes.com/celebrity/timothee_chalamet"
    }
  ],
  "content_rating": "PG-13",
  "critics_consensus": "Visually thrilling and narratively epic, Dune: Part Two continues Denis Villeneuve's adaptation of the beloved sci-fi series in spectacular form.",
  "description": "\"Dune: Part Two\" will explore the mythic journey of Paul Atreides as he unites with Chani and the Fremen while on a warpath of revenge against the conspirato...",
  "details": [
    {
      "label": "Director",
      "values": [
        "Denis Villeneuve"
      ]
    }
  ],
  "directors": [
    "Denis Villeneuve"
  ],
  "distributor": "Warner Bros. Pictures",
  "ems_id": "cecd223d-a20d-3268-bbef-9a4c847c673d",
  "genres": [
    "Sci-Fi"
  ],
  "network": null,
  "observed_at_ms": 1798478125208,
  "original_language": "English",
  "path": "m/dune_part_two",
  "popcornmeter": {
    "average_rating": 4.6,
    "rating_count": "25,000+ Ratings",
    "score_percent": 92,
    "sentiment": "positive",
    "verified_hot": true
  },
  "poster_url": "https://resizing.flixster.com/PgHhmCKS3hR6GUsVNlC-vZ9d90I=/ems.cHJkLWVtcy1hc3NldHMvbW92aWVzLzZhOTA0OTIzLTEwNDctNDhkNS1iNTc3LTY3MjBmNDc5OGU1Mi5qcGc=",
  "release_date": "2024-03-01",
  "release_date_streaming": "Apr 16, 2024",
  "release_date_theaters": "Mar 1, 2024, Wide",
  "runtime": "2h 46m",
  "scores_are_season_averages": false,
  "season_number": null,
  "seasons": [],
  "series_title": null,
  "title": "Dune: Part Two",
  "tomatometer": {
    "average_rating": 8.4,
    "certified_fresh": true,
    "fresh_count": 430,
    "review_count": 467,
    "rotten_count": 37,
    "score_percent": 92,
    "sentiment": "positive"
  },
  "top_critics": {
    "average_rating": null,
    "certified_fresh": true,
    "fresh_count": 68,
    "review_count": 78,
    "rotten_count": 10,
    "score_percent": 87,
    "sentiment": "positive"
  },
  "type": "movie",
  "url": "https://www.rottentomatoes.com/m/dune_part_two",
  "verified_popcornmeter": {
    "average_rating": 4.7,
    "rating_count": "5,000+ Verified Ratings",
    "score_percent": 95,
    "sentiment": "positive",
    "verified_hot": true
  },
  "where_to_watch": [
    {
      "available_seasons": null,
      "label": "Stream",
      "provider": "fandango",
      "sponsored": false,
      "url": "https://athome.fandango.com/content/browse/details/Dune-Part-Two/3031334?cmp=rt_where_to_watch"
    }
  ],
  "year": 2024
}
```

### Response fields

| Field | Meaning |
|---|---|
| `tomatometer.score_percent` | The percentage of professional critic reviews classified as positive (fresh). |
| `tomatometer.certified_fresh` | Boolean flag indicating whether the title meets the platform's requirements for Certified Fresh status. |
| `verified_popcornmeter.score_percent` | The percentage of verified ticket-buying audience members who rated the title positively. |
| `critics_consensus` | A short summary written by editors synthesizing overall critic reception. |
| `cast_and_crew[].role` | The character portrayed by the cast member or their assigned production credit. |
| `details[].label` | The category name for a technical production entry from the Movie Info section, such as Director or Producer. |
| `where_to_watch[].provider` | The slug identifier of the streaming service or rental platform offering the title. |
| `scores_are_season_averages` | Boolean indicating if the displayed scores represent an aggregate average across all seasons of a TV series. |

### Notes

- Provide either `path` (formatted as `m/<slug>` for movies or `tv/<slug>[/s01]` for TV series and seasons) or a full Rotten Tomatoes `url`.
- Unreleased titles or titles without sufficient reviews return `null` for score fields rather than numeric values.
- Sub-page URLs such as `/reviews` or `/cast-and-crew` automatically resolve to their parent title.
- To retrieve scores for multiple titles at once without full metadata, use [rottentomatoes/scores-bulk](scores-bulk.md), or fetch individual review quotes via [rottentomatoes/reviews](reviews.md).
- Data comes from Rotten Tomatoes and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rottentomatoes/title.json`](../../../catalog/models/rottentomatoes/title.json) · Store page: https://www.sandbase.ai/model/rottentomatoes/title
