# Gutendex Search Books API: pricing, parameters and code examples

`gutenberg-gutendex/search-books` · data API · Gutendex · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gutendex.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gutenberg-gutendex%2Fsearch-books#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Discover Project Gutenberg book ids and download links by title, author, topic, or language.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gutenberg-gutendex%2Fsearch-books#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gutenberg-gutendex%2Fsearch-books#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gutenberg-gutendex/search-books"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gutenberg-gutendex/search-books', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gutenberg-gutendex/search-books", {});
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
	result, err := c.Run(ctx, "gutenberg-gutendex/search-books", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gutenberg-gutendex/search-books` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1; Gutendex returns up to 32 per page).  |
| `sort` | string |  | Result ordering (default popular). ascending and descending are by book id on Gutendex; the gutenberg.org fallback orders descending by release date, which can differ slightly from id order, and refuses ascending.  |
| `limit` | number |  | Maximum books to return from the page (default 10, max 32).  |
| `query` | string |  | Another name for search; pass one of them.  |
| `topic` | string |  | Case-insensitive substring match against subjects and bookshelves, e.g. children or sci-fi.  |
| `search` | string |  | Search keywords matching author names and book titles, e.g. pride and prejudice.  |
| `copyright` | boolean |  | Filter by copyright status (false for public-domain works). Gutendex only: the gutenberg.org fallback refuses it.  |
| `languages` | array |  | Two-letter ISO 639-1 language codes, as a comma-separated string or a list, e.g. en, en,fr or ["de"]. The gutenberg.org fallback takes one language only.  |

## Details

This API searches the Project Gutenberg ebook catalog and returns matching books with metadata, download statistics, and direct links to format files such as EPUB, HTML, and plain text. Searches accept text keywords for titles and authors, topic keywords, language codes, copyright flags, and pagination parameters. All request parameters are optional.

### Use cases

- Find public-domain classic novels and their direct EPUB download links by title or author name.
- Filter ebooks by topic keywords like 'children' or 'sci-fi' to populate curated genre collections.
- Discover high-demand public-domain books by sorting catalog results by popularity.
- Retrieve direct text file URLs for literary works filtered by specific ISO 639-1 language codes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gutenberg-gutendex/search-books" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `copyright` | boolean | No | Filter by copyright status (false for public-domain works). Gutendex only: the gutenberg.org fallback refuses it. |
| `languages` | array<string> | No | Two-letter ISO 639-1 language codes, as a comma-separated string or a list, e.g. en, en,fr or ["de"]. The gutenberg.org fallback takes one language only. |
| `limit` | number | No | Maximum books to return from the page (default 10, max 32). |
| `page` | number | No | 1-based page number (default 1; Gutendex returns up to 32 per page). |
| `query` | string | No | Another name for search; pass one of them. |
| `search` | string | No | Search keywords matching author names and book titles, e.g. pride and prejudice. |
| `sort` | string | No | Result ordering (default popular). ascending and descending are by book id on Gutendex; the gutenberg.org fallback orders descending by release date, which can differ slightly from id order, and refuses ascending. |
| `topic` | string | No | Case-insensitive substring match against subjects and bookshelves, e.g. children or sci-fi. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "has_next": true,
  "page": 1,
  "results": [
    {
      "authors": [
        {
          "birth_year": 1775,
          "death_year": 1817,
          "name": "Austen, Jane"
        }
      ],
      "bookshelves": [
        "Best Books Ever Listings"
      ],
      "copyright": false,
      "cover_url": "https://www.gutenberg.org/cache/epub/1342/pg1342.cover.medium.jpg",
      "download_count": 208430,
      "epub_url": "https://www.gutenberg.org/ebooks/1342.epub3.images",
      "gutenberg_url": "https://www.gutenberg.org/ebooks/1342",
      "html_url": "https://www.gutenberg.org/ebooks/1342.html.images",
      "id": 1342,
      "languages": [
        "en"
      ],
      "media_type": "Text",
      "subjects": [
        "Courtship -- Fiction"
      ],
      "text_url": "https://www.gutenberg.org/ebooks/1342.txt.utf-8",
      "title": "Pride and Prejudice"
    }
  ],
  "source": "gutendex",
  "total_count": 79827
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of books matching the query across all pages, or null when using the catalog fallback. |
| `source` | The backend source that fulfilled the query, such as 'gutendex'. |
| `results[].id` | Project Gutenberg unique identifier for the book. |
| `results[].title` | Full title of the book. |
| `results[].authors[].name` | Author's name, formatted as last name followed by first name. |
| `results[].download_count` | Total recorded downloads for this book on Project Gutenberg. |
| `results[].copyright` | Boolean flag indicating if the work is copyrighted; false represents public domain. |
| `results[].epub_url` | Direct URL to download the EPUB format with images. |
| `results[].text_url` | Direct URL to the UTF-8 plain text version of the book. |
| `has_next` | Boolean indicating whether additional pages of results are available. |

### Notes

- Pagination uses 1-based indexing via the `page` parameter, returning up to 32 items per page with a configurable `limit` (default 10, maximum 32).
- Keywords can be passed using either `search` or `query`, while `languages` accepts an array or a comma-separated string of two-letter ISO 639-1 codes.
- If a single book's details are already known by identifier, retrieve its complete metadata using [gutenberg-gutendex/get-book](get-book.md).
- Data comes from Gutendex and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gutenberg-gutendex/search-books.json`](../../../catalog/models/gutenberg-gutendex/search-books.json) · Store page: https://www.sandbase.ai/model/gutenberg-gutendex/search-books
