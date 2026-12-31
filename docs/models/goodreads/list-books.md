# Goodreads Book Lists API: pricing, parameters and code examples

`goodreads/list-books` · data API · Goodreads · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/goodreads.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=goodreads%2Flist-books#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Community-voted book lists such as 'Best Books Ever' (list 1).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=goodreads%2Flist-books#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=goodreads%2Flist-books#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "goodreads/list-books", "list": "1"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('goodreads/list-books', {'list': '1'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("goodreads/list-books", {
  "list": "1"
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
	result, err := c.Run(ctx, "goodreads/list-books", sandbase.Params{
		"list": "1",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/goodreads/list-books` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `list` | string | yes | A Listopia list id (`1`, `1.Best_Books_Ever`) or list URL.  |
| `page` | number |  | 1-based page; pass `next_page` from the previous call.  |

## Details

This API returns details and ranked book entries for a Goodreads Listopia list. It requires a list ID, title slug, or list URL, and accepts an optional page number. Responses include list-level metadata such as creator info, voter totals, and tags, as well as a list of up to 100 ranked books per page.

### Use cases

- Building themed reading recommendation feeds based on community voting.
- Analyzing historical and popular community book rankings across different genres.
- Harvesting list tags and descriptions to map literary categories and user interests.
- Extracting ranked book identifiers to query full title profiles with the goodreads/book API.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/goodreads/list-books" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"list": "1"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `list` | string | Yes | A Listopia list id (`1`, `1.Best_Books_Ever`) or list URL. |
| `page` | number | No | 1-based page; pass `next_page` from the previous call. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "books": [
    {
      "authors": [
        {
          "author_id": 153394,
          "name": "Suzanne Collins",
          "url": "https://www.goodreads.com/author/show/153394.Suzanne_Collins"
        }
      ],
      "average_rating": 4.36,
      "book_id": 2767052,
      "editions_count": null,
      "image_url": "https://i.gr-assets.com/images/S/compressed.photo.goodreads.com/books/1586722975i/2767052._SX50_.jpg",
      "published_year": null,
      "rank": 1,
      "ratings_count": 10459422,
      "score": 4614540,
      "title": "The Hunger Games (The Hunger Games, #1)",
      "url": "https://www.goodreads.com/book/show/2767052-the-hunger-games",
      "votes": 46885,
      "work_id": null
    }
  ],
  "books_count": 80562,
  "created": "May 13th, 2008",
  "creator": {
    "name": "Michael Economy",
    "url": "https://www.goodreads.com/user/show/73-michael-economy",
    "user_id": 73
  },
  "description": "The best books ever, as voted on by the general Goodreads community.\n\nNote to librarians: do not edit this list's description.",
  "likes_count": 10792,
  "list_id": 1,
  "name": "Best Books Ever",
  "next_page": 2,
  "observed_at_ms": 1798333226711,
  "page": 1,
  "tags": [
    "best"
  ],
  "url": "https://www.goodreads.com/list/show/1.Best_Books_Ever",
  "voters_count": 300659
}
```

### Response fields

| Field | Meaning |
|---|---|
| `list_id` | Unique numeric identifier of the Goodreads Listopia list. |
| `books_count` | Total count of books included on the list across all pages. |
| `voters_count` | Total number of users who cast votes on this list. |
| `next_page` | The page index to pass into subsequent requests, or null when on the final page. |
| `books[].rank` | Position of the book on the list, ordered from highest score to lowest. |
| `books[].score` | Weighted point total assigned to the book by community voters. |
| `books[].votes` | Total number of users who voted for this specific book on the list. |
| `books[].book_id` | Unique numeric Goodreads identifier for the book. |
| `books[].average_rating` | Community-wide average rating for the book on a scale of 1 to 5. |

### Notes

- The `list` parameter accepts a numeric ID (e.g., `"1"`), an ID with slug (e.g., `"1.Best_Books_Ever"`), or a complete Goodreads list URL.
- Pagination is 1-based and returns up to 100 books per page; supply the value of `next_page` as the `page` parameter to fetch subsequent results.
- Fields such as `published_year`, `editions_count`, and `work_id` can be null; use [goodreads/book](book.md) with `book_id` to retrieve complete book metadata.
- Data comes from Goodreads and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/goodreads/list-books.json`](../../../catalog/models/goodreads/list-books.json) · Store page: https://www.sandbase.ai/model/goodreads/list-books
