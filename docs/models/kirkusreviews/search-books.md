# Kirkus Reviews Search Books API: pricing, parameters and code examples

`kirkusreviews/search-books` · data API · Kirkus Reviews · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kirkus-reviews.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kirkusreviews%2Fsearch-books#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the Kirkus review URL for a book before get_review, or check whether Kirkus reviewed it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kirkusreviews%2Fsearch-books#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kirkusreviews%2Fsearch-books#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kirkusreviews/search-books", "query": "dune"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kirkusreviews/search-books', {'query': 'dune'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kirkusreviews/search-books", {
  "query": "dune"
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
	result, err := c.Run(ctx, "kirkusreviews/search-books", sandbase.Params{
		"query": "dune",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kirkusreviews/search-books` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number.  |
| `query` | string | yes | Title or author words.  |

## Details

This API searches Kirkus Reviews for book records matching keywords from titles or author names. It requires a text query string and an optional 1-based page number. Responses return up to six book cards per page with metadata such as titles, review URLs, authors, genres, and award indicators.

### Use cases

- Find the direct Kirkus review URL for a book title before retrieving full review details.
- Verify whether a specific book or author has been reviewed by Kirkus Reviews.
- Check whether a reviewed title received a Kirkus Star distinction.
- Retrieve author slugs to look up additional biographical and bibliographic data.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kirkusreviews/search-books" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "dune"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page number. |
| `query` | string | Yes | Title or author words. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "next_page": 2,
  "observed_at_ms": 1798475591939,
  "page": 1,
  "query": "dune",
  "results": [
    {
      "authors": [
        {
          "name": "Brian Herbert",
          "slug": "brian-herbert"
        }
      ],
      "cover_url": "https://d1fd687oe6a92y.cloudfront.net/img/user-media/titles/title/cover/fd214bc4a81d4322a510c17e0bce177c/9780765322722.jpg.180x0_q85_autocrop.webp",
      "genre": "FICTION",
      "kirkus_id": "2000086055",
      "kirkus_star": false,
      "pub_date": {
        "iso": "2009-08-04",
        "text": "August 4, 2009"
      },
      "title": "THE WINDS OF DUNE",
      "url": "https://www.kirkusreviews.com/book-reviews/brian-herbert/the-winds-of-dune/"
    }
  ],
  "source_url": "https://www.kirkusreviews.com/search/books/?q=dune"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `page` | The current 1-based page number of search results. |
| `next_page` | The next page number available for pagination, or null if on the final page. |
| `results[].title` | The title of the reviewed book. |
| `results[].url` | The canonical URL for the book review on Kirkus Reviews. |
| `results[].kirkus_id` | The unique internal identifier assigned by Kirkus Reviews as a string. |
| `results[].kirkus_star` | Boolean flag indicating whether the book was awarded a Kirkus Star. |
| `results[].genre` | The broad literary genre or category of the book, such as FICTION or HISTORY. |
| `results[].authors[].name` | The full display name of a contributing author. |
| `results[].pub_date.iso` | The publication date of the book formatted as an ISO 8601 string (YYYY-MM-DD). |

### Notes

- Results are paginated with a fixed limit of 6 book cards per page; increment `page` using `next_page` to fetch more.
- Queries with no matching titles or authors return an empty array in `results`.
- Review URLs obtained from `results[].url` can be passed to [kirkusreviews/get-review](get-review.md) to fetch full review content.
- Data comes from Kirkus Reviews and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kirkusreviews/search-books.json`](../../../catalog/models/kirkusreviews/search-books.json) · Store page: https://www.sandbase.ai/model/kirkusreviews/search-books
