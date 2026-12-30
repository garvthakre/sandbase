# LibriVox audiobooks Advanced Search API: pricing, parameters and code examples

`librivox/advanced-search` · data API · LibriVox audiobooks · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/librivox-audiobooks.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=librivox%2Fadvanced-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search by reader name or keyword, restrict to complete or in-progress projects, or search solo/group projects; use search_audiobooks for id-rich JSON results.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=librivox%2Fadvanced-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=librivox%2Fadvanced-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "librivox/advanced-search", "title": "Count of Monte Cristo"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('librivox/advanced-search', {'title': 'Count of Monte Cristo'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("librivox/advanced-search", {
  "title": "Count of Monte Cristo"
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
	result, err := c.Run(ctx, "librivox/advanced-search", sandbase.Params{
		"title": "Count of Monte Cristo",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/librivox/advanced-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page (default 1); pass next_page to continue.  |
| `title` | string |  | Title.  |
| `author` | string |  | Author.  |
| `reader` | string |  | Reader (narrator) name  |
| `status` | string |  | Project status (default all)  |
| `genre_id` | string |  | Genre id from get_audiobook genres[].id; 0 or absent for any genre Pattern: ^[0-9]{1,6}$.  |
| `keywords` | string |  | Keywords.  |
| `sort_order` | string |  | alpha (default) or catalog_date (newest first)  |
| `project_type` | string |  | either (default), solo or group (collaborative) projects  |
| `recorded_language` | string |  | Catalogue language id (numeric string); absent for any language Pattern: ^[0-9]{1,6}$.  |

## Details

The LibriVox Advanced Search API returns paginated catalogue entries matching advanced search criteria, including cover images, project metadata, and direct download links. It accepts optional filter parameters such as title, author, narrator, keywords, genre ID, project type, and status. It is designed for queries that require filters not available in standard catalog lookups, such as narrowing by reader name or project format.

### Use cases

- Search for solo-narrator audiobook recordings of classic novels.
- Find all recordings performed by a specific reader across the catalogue.
- Filter audiobooks by language and genre using numeric identifier codes.
- Locate complete or in-progress projects containing specific topical keywords.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/librivox/advanced-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"title": "Count of Monte Cristo"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `author` | string | No | Author. |
| `genre_id` | string | No | Genre id from get_audiobook genres[].id; 0 or absent for any genre Pattern: ^[0-9]{1,6}$. |
| `keywords` | string | No | Keywords. |
| `page` | number | No | 1-based page (default 1); pass next_page to continue. |
| `project_type` | string | No | either (default), solo or group (collaborative) projects |
| `reader` | string | No | Reader (narrator) name |
| `recorded_language` | string | No | Catalogue language id (numeric string); absent for any language Pattern: ^[0-9]{1,6}$. |
| `sort_order` | string | No | alpha (default) or catalog_date (newest first) |
| `status` | string | No | Project status (default all) |
| `title` | string | No | Title. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 4,
  "next_page": null,
  "observed_at_ms": 1798478127573,
  "page": 1,
  "query": {
    "author": null,
    "genre_id": null,
    "keywords": null,
    "project_type": "either",
    "reader": null,
    "recorded_language": null,
    "sort_order": "alpha",
    "status": "all",
    "title": "Count of Monte Cristo"
  },
  "results": [
    {
      "author": {
        "dob": "1802",
        "dod": "1870",
        "id": "431",
        "name": "Alexandre Dumas",
        "url": "https://librivox.org/author/431"
      },
      "cover_url": "https://www.archive.org/download/LibrivoxCdCoverArt12/Count_Monte_Cristo_1110_thumb.jpg",
      "download_size": "1.3GB",
      "download_url": "https://archive.org/compress/count_monte_cristo_0711_librivox/formats=64KBPS MP3&file=/count_monte_cristo_0711_librivox.zip",
      "language": "English",
      "project_type": "Collaborative",
      "result_type": "Title",
      "slug": "the-count-of-monte-cristo-by-alexandre-dumas",
      "status": "Complete",
      "title": "The Count of Monte Cristo",
      "url": "https://librivox.org/the-count-of-monte-cristo-by-alexandre-dumas/"
    }
  ],
  "source_url": "https://librivox.org/advanced_search?title=Count+of+Monte+Cristo&author=&reader=&keywords=&genre_id=0&status=all&project_type=either&recorded_language=&sort_...",
  "total_pages": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of results found matching the query criteria. |
| `next_page` | The page number for the next set of results, or null if on the final page. |
| `page` | The current 1-based page index of the returned result set. |
| `total_pages` | The total number of result pages available for the given query. |
| `results[].title` | The full title of the audiobook release, including version distinctions. |
| `results[].author.name` | The full name of the author of the work. |
| `results[].project_type` | The recording style of the project, such as 'Collaborative' or 'Solo'. |
| `results[].status` | The production status of the audiobook project, such as 'Complete'. |
| `results[].download_url` | The full archive URL to download the compressed audio files for the project. |
| `results[].cover_url` | The public URL pointing to the thumbnail image of the audiobook cover art. |

### Notes

- Genre IDs and language codes must be submitted as numeric strings matching pattern ^[0-9]{1,6}$, with genre_id defaulting to 0 for all genres.
- Pagination is 1-based via the page parameter; subsequent pages can be fetched using the integer returned in next_page until it is null.
- For structured, ID-rich JSON searches without web-scraping catalogue rows, consider using [librivox/search-audiobooks](search-audiobooks.md).
- Specific genre IDs can be discovered by inspecting the genres array returned by [librivox/get-audiobook](get-audiobook.md).
- Data comes from LibriVox audiobooks and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/librivox/advanced-search.json`](../../../catalog/models/librivox/advanced-search.json) · Store page: https://www.sandbase.ai/model/librivox/advanced-search
