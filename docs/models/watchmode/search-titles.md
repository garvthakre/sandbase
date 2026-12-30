# Watchmode streaming availability Search Titles API: pricing, parameters and code examples

`watchmode/search-titles` · data API · Watchmode streaming availability · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/watchmode-streaming-availability.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=watchmode%2Fsearch-titles#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

First step for 'where can I stream X': search the title, pick the combined_title_id, then call get_title or get_availability.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=watchmode%2Fsearch-titles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=watchmode%2Fsearch-titles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "watchmode/search-titles", "query": "East of Eden"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('watchmode/search-titles', {'query': 'East of Eden'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("watchmode/search-titles", {
  "query": "East of Eden"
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
	result, err := c.Run(ctx, "watchmode/search-titles", sandbase.Params{
		"query": "East of Eden",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/watchmode/search-titles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Title or person name, e.g. `East of Eden`.  |

## Details

This endpoint searches Watchmode for movies, television series, and people matching a text query. It takes a search string and returns up to approximately 15 matching items with title identifiers, release years, media types, and cross-reference IDs for IMDb and TMDB.

### Use cases

- Find the combined_title_id needed to check streaming availability for a movie or TV show.
- Resolve a title name into external identifiers such as IMDb ID and TMDB ID.
- Build a typeahead search bar for movies, TV series, and industry professionals.
- Match an existing catalog item to Watchmode entries by querying the title and verifying the release year and media type.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/watchmode/search-titles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "East of Eden"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Title or person name, e.g. `East of Eden`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1798475578199,
  "people": [],
  "person_count": 0,
  "query": "East of Eden",
  "title_count": 11,
  "titles": [
    {
      "combined_title_id": "03230017",
      "imdb_id": "tt21097264",
      "poster_url": "https://cdn.watchmode.com/posters/03230017_vp38eafe1228d7c2b9_poster_w185.jpg",
      "slug": "east-of-eden-netflix",
      "title": "East of Eden",
      "tmdb_id": 258165,
      "tmdb_type": "tv",
      "type": "Limited Series",
      "url": "https://www.watchmode.com/tv/east-of-eden-netflix",
      "year": 2026
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `query` | The search term submitted in the request. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the search was executed. |
| `title_count` | The number of title objects returned in the titles array. |
| `person_count` | The number of person objects returned in the people array. |
| `titles[].combined_title_id` | Watchmode internal identifier string used to look up title details and availability. |
| `titles[].title` | Display name of the movie or television show. |
| `titles[].year` | Four-digit release year of the title. |
| `titles[].type` | Format classification of the title, such as Movie, TV Show, or Limited Series. |
| `titles[].imdb_id` | Alphanumeric IMDb title identifier starting with 'tt'. |
| `titles[].tmdb_id` | Numeric The Movie Database (TMDB) identifier. |

### Notes

- Results are capped at around 15 matches and do not support pagination.
- Because reverse ID lookups are not supported, you must search by title text and match against `imdb_id` or `tmdb_id` in the results.
- Pass the returned `combined_title_id` into [watchmode/get-title](get-title.md) for metadata or [watchmode/get-availability](get-availability.md) to view streaming providers.
- Data comes from Watchmode streaming availability and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/watchmode/search-titles.json`](../../../catalog/models/watchmode/search-titles.json) · Store page: https://www.sandbase.ai/model/watchmode/search-titles
