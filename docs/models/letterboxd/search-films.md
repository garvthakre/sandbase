# Letterboxd Title Search API: pricing, parameters and code examples

`letterboxd/search-films` · data API · Letterboxd · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/letterboxd.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=letterboxd%2Fsearch-films#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the Letterboxd slug or URL for a title before calling film, film_ratings or ratings_bulk.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=letterboxd%2Fsearch-films#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=letterboxd%2Fsearch-films#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "letterboxd/search-films", "query": "parasite"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('letterboxd/search-films', {'query': 'parasite'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("letterboxd/search-films", {
  "query": "parasite"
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
	result, err := c.Run(ctx, "letterboxd/search-films", sandbase.Params{
		"query": "parasite",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/letterboxd/search-films` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Title words to search for.  |
| `cursor` | string |  | `next_cursor` from the previous page.  |

## Details

This API searches for films on Letterboxd matching a title text query. It returns up to 20 films per page with metadata including names, directors, release years, canonical URLs, and Letterboxd identifiers. A pagination cursor is provided when additional result pages are available.

### Use cases

- Look up a movie title to obtain its Letterboxd slug before fetching detailed metadata.
- Disambiguate titles with identical names by cross-referencing release years and directors.
- Map internal film catalog records to Letterboxd numeric IDs and short IDs.
- Power title search and autocomplete inputs in movie tracking applications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/letterboxd/search-films" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "parasite"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | `next_cursor` from the previous page. |
| `query` | string | Yes | Title words to search for. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "next_cursor": "DwcpBMzNozgBl4scUFA%3D%3D",
  "observed_at_ms": 1798475532068,
  "query": "parasite",
  "results": [
    {
      "directors": [
        {
          "name": "Bong Joon Ho",
          "url": "https://letterboxd.com/director/bong-joon-ho/"
        }
      ],
      "film_id": "426406",
      "lid": "hTha",
      "name": "Parasite",
      "original_title": "기생충",
      "slug": "parasite-2019",
      "url": "https://letterboxd.com/film/parasite-2019/",
      "year": 2019
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `next_cursor` | Opaque pagination token to pass as the cursor parameter for fetching the next page of results. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the search query was processed. |
| `query` | The search string submitted in the request. |
| `results[].film_id` | Numeric identifier for the film on Letterboxd, formatted as a string. |
| `results[].lid` | Short alphanumeric identifier used for Letterboxd shortlinks. |
| `results[].name` | Display title of the film. |
| `results[].original_title` | Title of the film in its original release language, or null if identical to the display title. |
| `results[].slug` | URL-safe slug used to identify the film across other Letterboxd endpoints. |
| `results[].year` | Four-digit release year of the film as an integer. |
| `results[].directors[].name` | Full name of a credited director. |

### Notes

- Pagination returns up to 20 films per page; pass the `next_cursor` string into the `cursor` request parameter to retrieve the next page.
- Queries with no matching titles return an empty `results` list rather than an error.
- Use the returned `slug` to fetch full movie details via [letterboxd/film](film.md) or score breakdowns via [letterboxd/film-ratings](film-ratings.md).
- Data comes from Letterboxd and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/letterboxd/search-films.json`](../../../catalog/models/letterboxd/search-films.json) · Store page: https://www.sandbase.ai/model/letterboxd/search-films
