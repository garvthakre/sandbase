# Rotten Tomatoes Title Listings API: pricing, parameters and code examples

`rottentomatoes/browse` · data API · Rotten Tomatoes · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/rotten-tomatoes.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rottentomatoes%2Fbrowse#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use for what is playing, new on streaming, upcoming or top-rated by genre or service; pass next_cursor as cursor for more.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rottentomatoes%2Fbrowse#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rottentomatoes%2Fbrowse#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rottentomatoes/browse", "list": "movies_in_theaters"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rottentomatoes/browse', {'list': 'movies_in_theaters'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rottentomatoes/browse", {
  "list": "movies_in_theaters"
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
	result, err := c.Run(ctx, "rottentomatoes/browse", sandbase.Params{
		"list": "movies_in_theaters",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rottentomatoes/browse` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `list` | string | yes | movies_in_theaters (now playing), movies_at_home (streaming and rental), movies_coming_soon, or tv_series_browse.  |
| `sort` | string |  | Order. top_box_office is for movies_in_theaters only; movies_coming_soon has no audience sorts. Default: the site's default (popular).  |
| `cursor` | string |  | next_cursor from the previous page.  |
| `genres` | array |  | Genre slugs.  |
| `critics` | array |  | Tomatometer filter; tv_series_browse has no certified_fresh.  |
| `ratings` | array |  | Content ratings: g, pg, pg_13, r, nc_17, nr, ur for movies; tvy, tvy7, tvg, tvpg, tv14, tvma for tv_series_browse.  |
| `audience` | array |  | Popcornmeter filter; not on movies_coming_soon; tv_series_browse has no verified_hot.  |
| `affiliates` | array |  | Streaming services, for movies_at_home and tv_series_browse.  |

## Details

The Rotten Tomatoes Browse API returns curated discovery lists of movies and television series, including titles in theaters, coming soon, or available across streaming platforms. It accepts filtering parameters such as content rating, genre, streaming service, and audience or critic review statuses, along with sorting options and a cursor for pagination. Each record provides core metadata, scores, release status, and an item path for retrieving extended details.

### Use cases

- Populate a 'Now in Theaters' discovery feed sorted by top box office performance.
- Display newly released streaming movies filtered by specific providers such as Fandango.
- Build a weekly TV series guide displaying titles with high Tomatometer and Popcornmeter ratings.
- Track upcoming theatrical releases filtered by specific film genres.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rottentomatoes/browse" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"list": "movies_in_theaters"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `affiliates` | array<string> | No | Streaming services, for movies_at_home and tv_series_browse. |
| `audience` | array<string> | No | Popcornmeter filter; not on movies_coming_soon; tv_series_browse has no verified_hot. |
| `critics` | array<string> | No | Tomatometer filter; tv_series_browse has no certified_fresh. |
| `cursor` | string | No | next_cursor from the previous page. |
| `genres` | array<string> | No | Genre slugs. |
| `list` | string | Yes | movies_in_theaters (now playing), movies_at_home (streaming and rental), movies_coming_soon, or tv_series_browse. |
| `ratings` | array<string> | No | Content ratings: g, pg, pg_13, r, nc_17, nr, ur for movies; tvy, tvy7, tvg, tvpg, tv14, tvma for tv_series_browse. |
| `sort` | string | No | Order. top_box_office is for movies_in_theaters only; movies_coming_soon has no audience sorts. Default: the site's default (popular). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "filters": null,
  "items": [
    {
      "certified_fresh": false,
      "ems_id": "1c4622a7-af09-4d10-9e48-47063f7fb636",
      "path": "m/bts_world_tour_arirang_in_jakarta_live_viewing",
      "popcornmeter": null,
      "poster_url": "https://resizing.flixster.com/Eg0s3YT1Pxk6pBCuztBGivOn-2k=/164x246/v2/https://resizing.flixster.com/OYwccnH91D_gwFarpEJrlZzJDs8=/ems.cHJkLWVtcy1hc3NldHMvbW92...",
      "release_text": "Opens Dec 29, 2026",
      "title": "BTS World Tour 'Arirang' in Jakarta: Live Viewing",
      "tomatometer": null,
      "type": "movie",
      "url": "https://www.rottentomatoes.com/m/bts_world_tour_arirang_in_jakarta_live_viewing",
      "verified_hot": false
    }
  ],
  "list": "movies_in_theaters",
  "next_cursor": "Mjk=",
  "observed_at_ms": 1798475431889,
  "title": "Movies in Theaters (2026)"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `list` | The list category requested, such as movies_in_theaters, movies_at_home, movies_coming_soon, or tv_series_browse. |
| `title` | The display heading for the browse list, including any applicable year or category context. |
| `next_cursor` | An opaque string token to pass into the cursor parameter to retrieve the next page of 30 results. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the browse list data was recorded. |
| `items[].title` | The full title of the movie or television series. |
| `items[].path` | The relative Rotten Tomatoes slug path for the item, which can be passed to [rottentomatoes/title](title.md) to fetch detailed metadata. |
| `items[].tomatometer` | The percentage of positive professional critic reviews, expressed as an integer between 0 and 100, or null if insufficient reviews exist. |
| `items[].popcornmeter` | The percentage of positive audience ratings, expressed as an integer between 0 and 100, or null if insufficient ratings exist. |
| `items[].certified_fresh` | A boolean indicating whether the title holds the Certified Fresh distinction based on critic review thresholds. |
| `items[].release_text` | A plain text label indicating release type and date, such as 'Opens Dec 30, 2026'. |

### Notes

- Results return up to 30 titles per page; pass the returned 'next_cursor' string into the 'cursor' request parameter to load subsequent pages.
- Certain filters are restricted by list type: 'top_box_office' sort applies only to 'movies_in_theaters', and 'verified_hot' audience filters are not supported on 'movies_coming_soon' or 'tv_series_browse'.
- If no titles match the supplied filter combination, the API returns an empty 'items' array alongside a 'no_results' warning.
- Pass an entry's 'items[].path' to [rottentomatoes/title](title.md) to retrieve comprehensive details including cast, crew, and synopsis.
- Data comes from Rotten Tomatoes and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rottentomatoes/browse.json`](../../../catalog/models/rottentomatoes/browse.json) · Store page: https://www.sandbase.ai/model/rottentomatoes/browse
