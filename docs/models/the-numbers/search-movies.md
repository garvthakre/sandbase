# The Numbers Search Movies API: pricing, parameters and code examples

`the-numbers/search-movies` · data API · The Numbers · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/the-numbers.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=the-numbers%2Fsearch-movies#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here when you have a title, not a slug.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=the-numbers%2Fsearch-movies#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=the-numbers%2Fsearch-movies#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "the-numbers/search-movies", "query": "avatar"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('the-numbers/search-movies', {'query': 'avatar'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("the-numbers/search-movies", {
  "query": "avatar"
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
	result, err := c.Run(ctx, "the-numbers/search-movies", sandbase.Params{
		"query": "avatar",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/the-numbers/search-movies` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Movie or franchise title words, e.g. avatar.  |

## Details

This endpoint searches The Numbers catalog for movie and franchise titles matching a keyword query. It returns up to approximately 30 matching entries with their identifiers, release year, leading cast, director, and poster image URL. Provide a `query` string containing the title to search.

### Use cases

- Look up a film's identifier slug to use in subsequent movie detail queries.
- Find franchise identifier slugs to fetch aggregated franchise box office records.
- Power a title search bar with type, release year, and director metadata.
- Disambiguate movies that share the same title using release years and cast lists.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/the-numbers/search-movies" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "avatar"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Movie or franchise title words, e.g. avatar. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 24,
  "observed_at_ms": 1798475613358,
  "query": "avatar",
  "results": [
    {
      "cast": [],
      "director": null,
      "franchise_slug": "Avatar",
      "poster_url": null,
      "slug": null,
      "title": "Avatar",
      "type": "franchise",
      "url": "https://www.the-numbers.com/movies/franchise/Avatar",
      "year": null
    }
  ],
  "source_url": "https://www.the-numbers.com/search?q=avatar"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of matching search results returned. |
| `results[].type` | The classification of the record, either "movie" or "franchise". |
| `results[].title` | The official title of the movie or franchise. |
| `results[].year` | Four-digit release year for films, or null for franchise records. |
| `results[].slug` | Unique movie identifier string for detail queries, or null for franchise rows. |
| `results[].franchise_slug` | Unique franchise identifier string, or null for movie records. |
| `results[].director` | Full name of the movie director, or null for franchise entries. |
| `results[].cast` | Array of strings containing the names of primary credited cast members. |
| `results[].poster_url` | Direct URL to the title poster image, or null if no poster is available. |

### Notes

- Pass `results[].slug` to [the-numbers/get-movie](get-movie.md) or `results[].franchise_slug` to [the-numbers/get-franchise](get-franchise.md) for complete financial and release details.
- Results reflect the website search page and cap at around 30 rows with no pagination parameters.
- Records with `type` set to "franchise" return null for `year`, `director`, `poster_url`, and `slug`, and an empty array for `cast`.
- Data comes from The Numbers and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/the-numbers/search-movies.json`](../../../catalog/models/the-numbers/search-movies.json) · Store page: https://www.sandbase.ai/model/the-numbers/search-movies
