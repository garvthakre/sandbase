# Box Office Mojo Film Search API: pricing, parameters and code examples

`boxofficemojo/search` · data API · Box Office Mojo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/box-office-mojo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=boxofficemojo%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the IMDb id (tt...) of a film to pass to title.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=boxofficemojo%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=boxofficemojo%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "boxofficemojo/search", "query": "Oppenheimer"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('boxofficemojo/search', {'query': 'Oppenheimer'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("boxofficemojo/search", {
  "query": "Oppenheimer"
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
	result, err := c.Run(ctx, "boxofficemojo/search", sandbase.Params{
		"query": "Oppenheimer",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/boxofficemojo/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Film title or words from it.  |

## Details

This API searches Box Office Mojo for movies matching a text string and returns a list of matching records. Each result contains the movie's title, release year, IMDb identifier, genres, top cast, poster image link, and Box Office Mojo URL. It requires a single JSON parameter, `query`, containing the title or search terms.

### Use cases

- Resolve a movie title into an IMDb ID to query box office totals in [boxofficemojo/title](title.md).
- Power a movie search bar or autocomplete feature with matching titles, release years, and poster thumbnails.
- Identify film release years and top-billed cast members based on keyword searches.
- Retrieve the direct Box Office Mojo page URL for a specific film.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/boxofficemojo/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Oppenheimer"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Film title or words from it. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1798475561430,
  "query": "Oppenheimer",
  "results": [
    {
      "cast": [
        "Cillian Murphy"
      ],
      "genres": [
        "Biography"
      ],
      "imdb_id": "tt15398776",
      "poster_url": "https://m.media-amazon.com/images/M/MV5BN2JkMDc5MGQtZjg3YS00NmFiLWIyZmQtZTJmNTM5MjVmYTQ4XkEyXkFqcGc@._V1_SX132_CR0,0,132,192_.jpg",
      "title": "Oppenheimer",
      "url": "https://www.boxofficemojo.com/title/tt15398776/",
      "year": 2023
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the search response was observed. |
| `query` | The search query string passed in the request. |
| `results` | An array of film objects matching the search query, returned in site relevance order. |
| `results[].imdb_id` | The unique IMDb title identifier, formatted with a 'tt' prefix followed by digits. |
| `results[].title` | The name of the movie. |
| `results[].year` | The four-digit release year of the film as an integer. |
| `results[].genres` | A list of genre names associated with the title. |
| `results[].cast` | A list of names for the top-billed cast members. |
| `results[].poster_url` | A direct URL string pointing to the movie poster image. |
| `results[].url` | The canonical Box Office Mojo webpage URL for the movie. |

### Notes

- Queries with no matching titles return an empty `results` array.
- Results are returned in Box Office Mojo's default match order and do not support pagination parameters.
- Pass the `imdb_id` value to [boxofficemojo/title](title.md) to look up detailed box office numbers and release metadata.
- Data comes from Box Office Mojo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/boxofficemojo/search.json`](../../../catalog/models/boxofficemojo/search.json) · Store page: https://www.sandbase.ai/model/boxofficemojo/search
