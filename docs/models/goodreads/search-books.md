# Goodreads Book Search API: pricing, parameters and code examples

`goodreads/search-books` · data API · Goodreads · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/goodreads.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=goodreads%2Fsearch-books#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the Goodreads book id for a title or author before calling book, book_reviews or quotes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=goodreads%2Fsearch-books#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=goodreads%2Fsearch-books#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "goodreads/search-books", "query": "the hobbit"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('goodreads/search-books', {'query': 'the hobbit'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("goodreads/search-books", {
  "query": "the hobbit"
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
	result, err := c.Run(ctx, "goodreads/search-books", sandbase.Params{
		"query": "the hobbit",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/goodreads/search-books` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; pass `next_page` from the previous call.  |
| `query` | string | yes | Title, author name or ISBN.  |

## Details

This API searches Goodreads books by title, author name, or ISBN, returning matching book records with author details, ratings, and identifiers. It requires a query string and accepts an optional page number. Standard search pages return up to 20 results per page.

### Use cases

- Find a Goodreads book_id by title or author to pass into the book details API.
- Resolve an exact ISBN into a specific Goodreads book edition record.
- Display Goodreads search suggestions and book covers in a reading application.
- Check average ratings and total ratings counts across multiple matching editions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/goodreads/search-books" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "the hobbit"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page; pass `next_page` from the previous call. |
| `query` | string | Yes | Title, author name or ISBN. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "next_page": 2,
  "observed_at_ms": 1798333225941,
  "page": 1,
  "query": "the hobbit",
  "results": [
    {
      "authors": [
        {
          "author_id": 656983,
          "name": "J.R.R. Tolkien",
          "url": "https://www.goodreads.com/author/show/656983.J_R_R_Tolkien"
        }
      ],
      "average_rating": 4.3,
      "book_id": 5907,
      "editions_count": 1449,
      "image_url": "https://m.media-amazon.com/images/S/compressed.photo.goodreads.com/books/1546071216i/5907.jpg",
      "published_year": 2002,
      "ratings_count": 4696233,
      "title": "The Hobbit, or There and Back Again",
      "url": "https://www.goodreads.com/book/show/5907.The_Hobbit_or_There_and_Back_Again",
      "work_id": 1540236
    }
  ],
  "total_results": 1446
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].book_id` | Unique numeric identifier for the book edition on Goodreads. |
| `results[].work_id` | Numeric identifier for the overarching work grouping all its editions. |
| `results[].title` | Title of the book edition. |
| `results[].authors[].name` | Display name of a contributing author. |
| `results[].average_rating` | Average user rating on a 1.00 to 5.00 scale. |
| `results[].ratings_count` | Total count of user ratings submitted for this title. |
| `results[].published_year` | Four-digit publication year of the edition or work. |
| `results[].editions_count` | Total number of alternate editions recorded for the work. |
| `next_page` | Integer page number to supply in the next request, or null if no further pages exist. |
| `total_results` | Total number of search matches found across all pages. |

### Notes

- Pagination uses 1-based indexing; supply the value from `next_page` to the `page` parameter to fetch the next 20 results.
- An exact ISBN query returns only the matching single edition, whereas unknown queries return an empty `results` list.
- Use the retrieved `book_id` to query [goodreads/book](book.md) for full metadata or [goodreads/book-reviews](book-reviews.md) for user commentary.
- If the standard search page is unavailable, page 1 returns search-box suggestions with at most 5 results, null values for `published_year` and `editions_count`, and no subsequent pages.
- Data comes from Goodreads and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/goodreads/search-books.json`](../../../catalog/models/goodreads/search-books.json) · Store page: https://www.sandbase.ai/model/goodreads/search-books
