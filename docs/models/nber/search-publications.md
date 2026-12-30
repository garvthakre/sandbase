# NBER Working Papers Search Publications API: pricing, parameters and code examples

`nber/search-publications` · data API · NBER Working Papers · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nber-working-papers.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nber%2Fsearch-publications#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Searching NBER conference volumes, books, book chapters, or research videos.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nber%2Fsearch-publications#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nber%2Fsearch-publications#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nber/search-publications"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nber/search-publications', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nber/search-publications", {});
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
	result, err := c.Run(ctx, "nber/search-publications", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nber/search-publications` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1).  |
| `query` | string |  | Optional search keyword.  |
| `sort_by` | string |  | Optional sort field (e.g. public_date).  |
| `per_page` | number |  | Results per page (default 20, max 100).  |
| `content_type` | string |  | NBER content type (default book).  |
| `continuation` | string |  | Opaque pagination token from a previous response.  |

## Details

This API searches National Bureau of Economic Research (NBER) publications, including books, chapters, working papers, and research videos. It accepts optional search parameters such as content type, keyword query, sort order, and pagination options. It returns a paginated list of publication records with titles, authors, web links, and NBER internal identifiers.

### Use cases

- Locate NBER conference volumes and books published on specific economic topics.
- Search for book chapters or research videos by keyword.
- Retrieve NBER internal node identifiers (nid) and web URLs for publication cataloging.
- Filter and paginate through NBER publications across different media types.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nber/search-publications" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `content_type` | string | No | NBER content type (default book). |
| `continuation` | string | No | Opaque pagination token from a previous response. |
| `page` | number | No | 1-based page number (default 1). |
| `per_page` | number | No | Results per page (default 20, max 100). |
| `query` | string | No | Optional search keyword. |
| `sort_by` | string | No | Optional sort field (e.g. public_date). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content_type": "book",
  "items": [
    {
      "abstract": null,
      "authors": [
        "Susan N. Houseman"
      ],
      "content_type": "book",
      "display_date": null,
      "display_type": "Book - Conference Volume",
      "new_this_week": null,
      "nid": "1075088",
      "paper_id": null,
      "title": "The Changing Nature of Work",
      "url": "https://www.nber.org/books-and-chapters/changing-nature-work"
    }
  ],
  "page": 1,
  "per_page": 20,
  "source_url": "https://www.nber.org/api/v1/working_page_search/contentType/book/_/_/search?page=1&perPage=20",
  "total_results": 1329
}
```

### Response fields

| Field | Meaning |
|---|---|
| `content_type` | The content type filter applied to the search results, defaulting to book. |
| `items[].title` | The title of the publication or media item. |
| `items[].authors[]` | The name of a contributing author or editor. |
| `items[].nid` | The unique NBER numerical content node identifier as a string. |
| `items[].display_type` | The human-readable publication category, such as 'Book - Conference Volume'. |
| `items[].url` | The canonical URL to the publication page on nber.org. |
| `page` | The current 1-based page number returned in the response. |
| `per_page` | The number of items requested per page, capped at a maximum of 100. |
| `total_results` | The total count of matching publication records available across all pages. |

### Notes

- Results default to 20 items per page and support up to 100 via the `per_page` parameter.
- Pagination can be navigated using 1-based `page` offsets or opaque `continuation` tokens from previous requests.
- To search strictly for standard working papers or fetch full paper details by ID, use [nber/search-papers](search-papers.md) or [nber/get-paper](get-paper.md).
- Data comes from NBER Working Papers and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nber/search-publications.json`](../../../catalog/models/nber/search-publications.json) · Store page: https://www.sandbase.ai/model/nber/search-publications
