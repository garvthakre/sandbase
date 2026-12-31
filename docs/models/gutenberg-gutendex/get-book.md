# Gutendex Book Details API: pricing, parameters and code examples

`gutenberg-gutendex/get-book` · data API · Gutendex · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gutendex.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gutenberg-gutendex%2Fget-book#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Fetch full metadata and download links for a specific Project Gutenberg book id.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gutenberg-gutendex%2Fget-book#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gutenberg-gutendex%2Fget-book#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gutenberg-gutendex/get-book", "id": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gutenberg-gutendex/get-book', {'id': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gutenberg-gutendex/get-book", {
  "id": 10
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
	result, err := c.Run(ctx, "gutenberg-gutendex/get-book", sandbase.Params{
		"id": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gutenberg-gutendex/get-book` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | number | yes | Numeric Project Gutenberg book id, e.g. 1342 for Pride and Prejudice.  |

## Details

This API retrieves detailed metadata and direct file links for a single Project Gutenberg book. It requires a numeric book identifier as input. The returned record includes the title, subjects, bookshelves, language codes, summary, and direct download URLs.

### Use cases

- Displaying detailed book information and cover art on an e-reader or digital library catalog page.
- Fetching direct download URLs for EPUB, HTML, or plain text formats by book ID.
- Checking copyright status and download counts for public-domain book analytics.
- Retrieving library classifications like subjects and bookshelves for automated cataloging.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gutenberg-gutendex/get-book" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | number | Yes | Numeric Project Gutenberg book id, e.g. 1342 for Pride and Prejudice. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "authors": [],
  "bookshelves": [
    "Banned Books List from the American Library Association"
  ],
  "copyright": false,
  "cover_url": "https://www.gutenberg.org/cache/epub/10/pg10.cover.medium.jpg",
  "download_count": 24756,
  "epub_url": "https://www.gutenberg.org/ebooks/10.epub3.images",
  "gutenberg_url": "https://www.gutenberg.org/ebooks/10",
  "html_url": "https://www.gutenberg.org/ebooks/10.html.images",
  "id": 10,
  "languages": [
    "en"
  ],
  "media_type": "Text",
  "subjects": [
    "Bible"
  ],
  "summaries": [
    "\"The King James Version of the Bible\" is an English translation of the Christian Bible commissioned in 1604 and published in 1611 under King James VI and I. ..."
  ],
  "text_url": "https://www.gutenberg.org/ebooks/10.txt.utf-8",
  "title": "The King James Version of the Bible",
  "translators": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique numeric Project Gutenberg book identifier. |
| `title` | The primary title of the book as a string. |
| `copyright` | Boolean indicating whether the book is protected by copyright. |
| `download_count` | The total number of times the book has been downloaded from Project Gutenberg. |
| `languages[]` | List of standard language codes the book is written in, such as 'en'. |
| `bookshelves[]` | Curated Project Gutenberg collection or category tags associated with the book. |
| `subjects[]` | Library of Congress or topical subject classifications for the work. |
| `cover_url` | Direct URL to the medium-sized JPEG cover image file. |
| `epub_url` | Direct URL to download the book in EPUB format with images. |
| `text_url` | Direct URL to the plain text version encoded in UTF-8. |

### Notes

- The 'id' parameter must be an integer matching an existing Project Gutenberg catalog entry.
- If you do not have a specific book ID, use [gutenberg-gutendex/search-books](search-books.md) to look up books by title, author, or topic.
- Contributor arrays such as 'authors' and 'translators' return empty lists when not specified in the catalog record.
- Data comes from Gutendex and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gutenberg-gutendex/get-book.json`](../../../catalog/models/gutenberg-gutendex/get-book.json) · Store page: https://www.sandbase.ai/model/gutenberg-gutendex/get-book
