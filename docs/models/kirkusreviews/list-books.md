# Kirkus Reviews Book Catalog API: pricing, parameters and code examples

`kirkusreviews/list-books` · data API · Kirkus Reviews · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kirkus-reviews.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kirkusreviews%2Flist-books#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List Kirkus-reviewed book titles, authors, review links, and star ratings filtered by genre, subgenre, bestsellers, and award status.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kirkusreviews%2Flist-books#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kirkusreviews%2Flist-books#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kirkusreviews/list-books", "genre": "fiction"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kirkusreviews/list-books', {'genre': 'fiction'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kirkusreviews/list-books", {
  "genre": "fiction"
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
	result, err := c.Run(ctx, "kirkusreviews/list-books", sandbase.Params{
		"genre": "fiction",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kirkusreviews/list-books` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number.  |
| `sort` | string |  | available_now lists the most recently released books first; coming_soon lists upcoming releases.  |
| `genre` | string | yes | Kirkus genre.  |
| `subgenre` | string |  | Subgenre slug within the genre, e.g. espionage under thriller-suspense. Pattern: ^[a-z0-9-]{1,100}$.  |
| `stars_only` | boolean |  | Only Kirkus-starred books.  |
| `bestsellers` | boolean |  | Bestsellers.  |
| `award_winners` | boolean |  | Award winners and finalists.  |
| `critical_recommendations` | boolean |  | Critical recommendations.  |

## Details

This API returns paginated lists of Kirkus-reviewed books filtered by genre and optional subgenre. It requires a genre slug and accepts optional flags for Kirkus Stars, award winners, bestsellers, and critical recommendations, as well as sort controls. Each record includes titles, authors, review links, publication dates, and Kirkus Star designations.

### Use cases

- Populating a genre-specific discovery shelf with upcoming or newly released fiction titles.
- Curating a reading list filtered exclusively to Kirkus-starred books in specific subgenres.
- Highlighting recent award winners and critical recommendations on an editorial book blog.
- Fetching direct Kirkus review URLs and cover image links for catalog enrichment.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kirkusreviews/list-books" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"genre": "fiction"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `award_winners` | boolean | No | Award winners and finalists. |
| `bestsellers` | boolean | No | Bestsellers. |
| `critical_recommendations` | boolean | No | Critical recommendations. |
| `genre` | string | Yes | Kirkus genre. |
| `page` | number | No | 1-based page number. |
| `sort` | string | No | available_now lists the most recently released books first; coming_soon lists upcoming releases. |
| `stars_only` | boolean | No | Only Kirkus-starred books. |
| `subgenre` | string | No | Subgenre slug within the genre, e.g. espionage under thriller-suspense. Pattern: ^[a-z0-9-]{1,100}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "next_page": 2,
  "observed_at_ms": 1798478137658,
  "page": 1,
  "results": [
    {
      "authors": [
        {
          "name": "Leigh Bardugo",
          "slug": "leigh-bardugo"
        }
      ],
      "cover_url": "https://d1fd687oe6a92y.cloudfront.net/img/user-media/titles/title/cover/f9177c7c7e564dd0aa2a8f0ed8e31164/ae628c50968b4fd9880b1c424c280c3b.jpg.200x0_q85_autoc...",
      "genre": "SCIENCE FICTION & FANTASY",
      "kirkus_id": "2000299538",
      "kirkus_star": true,
      "pub_date": {
        "iso": "2026-09-15",
        "text": "September 15, 2026"
      },
      "title": "DEAD BEAT",
      "url": "https://www.kirkusreviews.com/book-reviews/leigh-bardugo/dead-beat-3/"
    }
  ],
  "source_url": "https://www.kirkusreviews.com/discover-books/fiction?order=0"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `page` | The 1-based index of the current results page. |
| `next_page` | The page number for the next set of results, or null if on the last page. |
| `results[].kirkus_id` | The unique numeric identifier for the review entry on Kirkus, formatted as a string. |
| `results[].title` | The title of the reviewed book. |
| `results[].authors[].name` | The display name of an author. |
| `results[].authors[].slug` | The URL slug identifying the author profile. |
| `results[].kirkus_star` | Boolean flag indicating whether the title was awarded a Kirkus Star for exceptional merit. |
| `results[].pub_date.iso` | The book release date formatted as an ISO 8601 date string (YYYY-MM-DD), or null when unavailable. |
| `results[].cover_url` | The hosted image URL for the book cover thumbnail. |
| `results[].url` | The canonical URL to the full review on Kirkus Reviews. |

### Notes

- Each page returns up to 6 book entries.
- The `sort` parameter accepts `popularity`, `available_now` (most recent releases first), or `coming_soon` (upcoming titles).
- Subgenre slugs can be discovered from category paths returned by [kirkusreviews/get-review](get-review.md).
- The `pub_date` object will be null if Kirkus does not have a confirmed release date on file.
- Data comes from Kirkus Reviews and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kirkusreviews/list-books.json`](../../../catalog/models/kirkusreviews/list-books.json) · Store page: https://www.sandbase.ai/model/kirkusreviews/list-books
