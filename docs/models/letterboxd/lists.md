# Letterboxd Lists API: pricing, parameters and code examples

`letterboxd/lists` · data API · Letterboxd · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/letterboxd.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=letterboxd%2Flists#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Which curated lists a film appears in: pass `film` (slug, Letterboxd URL or boxd.it link), `tmdb_id` or `imdb_id`, pick a `sort` and page through with `page`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=letterboxd%2Flists#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=letterboxd%2Flists#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "letterboxd/lists", "film": "interstellar"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('letterboxd/lists', {'film': 'interstellar'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("letterboxd/lists", {
  "film": "interstellar"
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
	result, err := c.Run(ctx, "letterboxd/lists", sandbase.Params{
		"film": "interstellar",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/letterboxd/lists` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `film` | string |  | Film slug, Letterboxd film URL or boxd.it link.  |
| `page` | number |  | 1-based page of twelve lists.  |
| `sort` | string |  | popular = list popularity; updated = when updated (the page's default); name; newest/oldest = when published.  |
| `imdb_id` | string |  | IMDb title id; resolved through letterboxd.com/imdb/<id>/. Pattern: ^tt[0-9]+$.  |
| `tmdb_id` | string |  | TMDB movie id; resolved through letterboxd.com/tmdb/<id>/. Pattern: ^[0-9]+$.  |

## Details

The Letterboxd Lists API returns public curated lists that include a specified film, delivered twelve lists per page. Requests require a film identifier provided via a Letterboxd slug or URL, IMDb title ID, or TMDB movie ID. Responses include list metadata, descriptions, creator details, total film counts, and engagement metrics.

### Use cases

- Discover thematic collections and recommendation lists that feature a specific movie.
- Identify which official or highly-followed lists include a newly released or classic title.
- Analyze community sentiment and list inclusion frequency across different movie genres.
- Extract list identifiers to inspect other related titles using list retrieval endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/letterboxd/lists" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"film": "interstellar"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `film` | string | No | Film slug, Letterboxd film URL or boxd.it link. |
| `imdb_id` | string | No | IMDb title id; resolved through letterboxd.com/imdb/<id>/. Pattern: ^tt[0-9]+$. |
| `page` | number | No | 1-based page of twelve lists. |
| `sort` | string | No | popular = list popularity; updated = when updated (the page's default); name; newest/oldest = when published. |
| `tmdb_id` | string | No | TMDB movie id; resolved through letterboxd.com/tmdb/<id>/. Pattern: ^[0-9]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "lid": "4VZ8",
  "lists": [
    {
      "comment_count": 36000,
      "comment_count_display": "36K",
      "description": "As of December 21, 2026. Curated by Dave Vis, extracted from here. This list ranks narrative feature films by average member rating. See all films that have ...",
      "film_count": 500,
      "like_count": 467000,
      "like_count_display": "467K",
      "list_id": "207314",
      "name": "Letterboxd's Top 500 Films",
      "owner": {
        "display_name": "Official Lists",
        "handle": "official",
        "url": "https://letterboxd.com/official/"
      },
      "slug": "letterboxds-top-500-films",
      "url": "https://letterboxd.com/official/list/letterboxds-top-500-films/"
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798478118683,
  "page": 1,
  "slug": "interstellar",
  "sort": "popular",
  "url": "https://letterboxd.com/film/interstellar/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `lists[]` | List of public curated collections that contain the requested film. |
| `lists[].list_id` | Unique string identifier for the list. |
| `lists[].name` | Display title of the list. |
| `lists[].description` | Text preview snippet of the list's description. |
| `lists[].film_count` | Total integer count of films contained in the list. |
| `lists[].like_count` | Estimated total number of likes received by the list. |
| `lists[].like_count_display` | Formatted like count string as displayed on Letterboxd (e.g., '467K'). |
| `lists[].owner.handle` | Letterboxd username of the list owner. |
| `next_page` | Integer index of the next page of results, or null if no further pages exist. |
| `sort` | The sort order applied to the results, such as 'popular', 'updated', or 'newest'. |

### Notes

- Identify the film using `film` (slug or URL), `imdb_id` (format `tt0000000`), or `tmdb_id` (numeric string).
- Results return 12 lists per page; paginate sequentially using the 1-based `page` parameter or the `next_page` value.
- Supported `sort` values are `popular`, `updated`, `name`, `newest`, and `oldest`.
- To retrieve the movies inside a discovered list, pass its slug or URL to [letterboxd/list-entries](list-entries.md).
- Data comes from Letterboxd and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/letterboxd/lists.json`](../../../catalog/models/letterboxd/lists.json) · Store page: https://www.sandbase.ai/model/letterboxd/lists
