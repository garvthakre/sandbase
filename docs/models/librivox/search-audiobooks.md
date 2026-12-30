# LibriVox audiobooks Search Audiobooks API: pricing, parameters and code examples

`librivox/search-audiobooks` · data API · LibriVox audiobooks · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/librivox-audiobooks.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=librivox%2Fsearch-audiobooks#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find audiobook ids and catalogue URLs by title, author or genre, or list recently catalogued projects; follow with get_audiobook for sections and readers.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=librivox%2Fsearch-audiobooks#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=librivox%2Fsearch-audiobooks#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "librivox/search-audiobooks"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('librivox/search-audiobooks', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("librivox/search-audiobooks", {});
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
	result, err := c.Run(ctx, "librivox/search-audiobooks", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/librivox/search-audiobooks` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `genre` | string |  | Genre name exactly as the catalogue spells it (e.g. Science Fiction, Poetry).  |
| `limit` | number |  | Page size, 1..50 (default 20).  |
| `since` | number |  | Only projects catalogued after this Unix timestamp (seconds).  |
| `title` | string |  | Title filter. The feed matches the phrase anywhere in the title; prefix with ^ to anchor at the start (e.g. ^pride).  |
| `author` | string |  | Author filter: the feed matches on the author's last name (e.g. Austen).  |
| `offset` | number |  | Zero-based offset into the matching list (default 0); pass next_offset to continue.  |

## Details

This endpoint searches and lists public domain audiobooks from the LibriVox catalogue. It accepts optional filters for title, author surname, genre, and publication timestamp, returning paginated results with metadata and download links. Results include book identifiers, duration, author details, and direct URLs for RSS feeds and archive ZIP files.

### Use cases

- Search for audiobooks by keyword or exact starting title phrase.
- Retrieve all audiobooks catalogued for a specific author's last name.
- Filter audiobooks by genre to build category-specific browsing lists.
- Poll for recently catalogued audiobooks using a Unix timestamp filter.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/librivox/search-audiobooks" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `author` | string | No | Author filter: the feed matches on the author's last name (e.g. Austen). |
| `genre` | string | No | Genre name exactly as the catalogue spells it (e.g. Science Fiction, Poetry). |
| `limit` | number | No | Page size, 1..50 (default 20). |
| `offset` | number | No | Zero-based offset into the matching list (default 0); pass next_offset to continue. |
| `since` | number | No | Only projects catalogued after this Unix timestamp (seconds). |
| `title` | string | No | Title filter. The feed matches the phrase anywhere in the title; prefix with ^ to anchor at the start (e.g. ^pride). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "books": [
    {
      "authors": [
        {
          "dob": "1802",
          "dod": "1870",
          "first_name": "Alexandre",
          "id": "431",
          "last_name": "Dumas",
          "url": "https://librivox.org/author/431"
        }
      ],
      "copyright_year": "1844",
      "description": "The Count of Monte Cristo (French: Le Comte de Monte-Cristo) is an adventure novel by Alexandre Dumas, père. It is often considered, along with The Three Mus...",
      "description_html": "<i>The Count of Monte Cristo</i> (French: <i>Le Comte de Monte-Cristo</i>) is an adventure novel by Alexandre Dumas, père. It is often considered, along with...",
      "id": "47",
      "language": "English",
      "num_sections": 128,
      "title": "Count of Monte Cristo",
      "total_time": "49:43:15",
      "total_time_seconds": 178995,
      "url_librivox": "https://librivox.org/the-count-of-monte-cristo-by-alexandre-dumas/",
      "url_other": null,
      "url_project": "https://en.wikipedia.org/wiki/Count_of_Monte_Cristo",
      "url_rss": "https://librivox.org/rss/47",
      "url_text_source": "https://www.gutenberg.org/etext/1184",
      "url_zip_file": "https://archive.org/compress/count_monte_cristo_0711_librivox/formats=64KBPS MP3&file=/count_monte_cristo_0711_librivox.zip"
    }
  ],
  "count": 20,
  "next_offset": 20,
  "observed_at_ms": 1798475463643,
  "query": {
    "author": null,
    "genre": null,
    "limit": 20,
    "offset": 0,
    "since": null,
    "title": null
  },
  "source_url": "https://librivox.org/api/feed/audiobooks/?format=json&limit=20&offset=0"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `books[].id` | Unique LibriVox project identifier for the audiobook as a string. |
| `books[].title` | Full title of the audiobook. |
| `books[].authors[].id` | Unique identifier for the author. |
| `books[].authors[].last_name` | Author's surname used for author-level catalogue filtering. |
| `books[].num_sections` | Total number of recorded chapters or audio sections in the project. |
| `books[].total_time_seconds` | Complete running time of the audiobook measured in seconds. |
| `books[].url_librivox` | Web page URL for the audiobook on librivox.org. |
| `books[].url_zip_file` | Direct download link to the complete MP3 ZIP archive hosted on Archive.org. |
| `next_offset` | Zero-based offset index to pass in subsequent requests to retrieve the next page of results. |

### Notes

- Paginate using `limit` (between 1 and 50, defaulting to 20) and `offset`, continuing with the returned `next_offset` value.
- Title search matches anywhere in the string by default; prepend `^` to match only from the beginning of the title.
- To retrieve individual audio section details and reader assignments for a book, pass the book `id` to [librivox/get-audiobook](get-audiobook.md).
- Data comes from LibriVox audiobooks and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/librivox/search-audiobooks.json`](../../../catalog/models/librivox/search-audiobooks.json) · Store page: https://www.sandbase.ai/model/librivox/search-audiobooks
