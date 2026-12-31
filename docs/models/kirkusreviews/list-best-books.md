# Kirkus Reviews Annual Best Books API: pricing, parameters and code examples

`kirkusreviews/list-best-books` · data API · Kirkus Reviews · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kirkus-reviews.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kirkusreviews%2Flist-best-books#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Which books Kirkus named best of a year in a category.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kirkusreviews%2Flist-best-books#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kirkusreviews%2Flist-best-books#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kirkusreviews/list-best-books", "category": "nonfiction", "year": 2025}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kirkusreviews/list-best-books', {'category': 'nonfiction', 'year': 2025})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kirkusreviews/list-best-books", {
  "category": "nonfiction",
  "year": 2025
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
	result, err := c.Run(ctx, "kirkusreviews/list-best-books", sandbase.Params{
		"category": "nonfiction",
		"year": 2025,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kirkusreviews/list-best-books` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number.  |
| `year` | number | yes | Best-of year; Kirkus posts lists late in each year.  |
| `category` | string | yes | Category.  |

## Details

This API retrieves Kirkus Reviews' annual Best Books selections for a specified year and category. It requires a category slug, such as fiction or nonfiction, a target year, and an optional 1-based page number. The endpoint returns 9 book entries per page alongside pagination metadata.

### Use cases

- Displaying annual top-rated book awards within a bookstore or digital library catalog.
- Gathering historical year-end best book selections across categories like nonfiction, fiction, and young-adult.
- Filtering end-of-year award winners that received the Kirkus Star distinction.
- Finding author slugs and Kirkus book IDs to query detailed review data from related endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kirkusreviews/list-best-books" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category": "nonfiction", "year": 2025}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | Yes | Category. |
| `page` | number | No | 1-based page number. |
| `year` | number | Yes | Best-of year; Kirkus posts lists late in each year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "nonfiction",
  "next_page": 2,
  "observed_at_ms": 1798478138062,
  "page": 1,
  "results": [
    {
      "authors": [
        {
          "name": "Scott Anderson",
          "slug": "scott-anderson"
        }
      ],
      "cover_url": "https://d1fd687oe6a92y.cloudfront.net/img/user-media/titles/title/cover/7257e20b32804164ad4bf08be8b1fcde/f2faef938cb54c90b30b2539eda49217.jpg.200x0_q85_autoc...",
      "genre": "NONFICTION",
      "kirkus_id": "2000274651",
      "kirkus_star": true,
      "pub_date": {
        "iso": "2025-08-05",
        "text": "August 5, 2025"
      },
      "title": "KING OF KINGS",
      "url": "https://www.kirkusreviews.com/book-reviews/scott-anderson/king-of-kings-2/"
    }
  ],
  "source_url": "https://www.kirkusreviews.com/best-of/2025/nonfiction/books/",
  "year": 2025
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category` | The category slug for the list, such as nonfiction or fiction. |
| `year` | The 4-digit release year of the Best Books list. |
| `page` | The current 1-based page number returned. |
| `next_page` | The page number for the subsequent batch of results, or null if on the last page. |
| `results[].kirkus_id` | The unique numerical identifier string assigned to the title by Kirkus. |
| `results[].title` | The title of the book in uppercase text. |
| `results[].authors[].name` | The full name of the author. |
| `results[].kirkus_star` | A boolean indicating whether the book was awarded a Kirkus Star. |
| `results[].pub_date.iso` | The publication date of the book in YYYY-MM-DD format. |
| `results[].cover_url` | The absolute URL pointing to the book's cover image asset. |

### Notes

- Supported categories include fiction, nonfiction, indie, middle-grade, picture-books, young-adult, and audiobook.
- Results return up to 9 book cards per page; requesting a page beyond the final page returns an empty list in the results field.
- Kirkus releases its annual Best Books lists late in the calendar year.
- To look up detailed reviews for titles returned by this endpoint, pass the review path or ID to [kirkusreviews/get-review](get-review.md).
- Data comes from Kirkus Reviews and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kirkusreviews/list-best-books.json`](../../../catalog/models/kirkusreviews/list-best-books.json) · Store page: https://www.sandbase.ai/model/kirkusreviews/list-best-books
