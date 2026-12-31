# Kirkus Reviews Themed Book Lists API: pricing, parameters and code examples

`kirkusreviews/list-book-lists` · data API · Kirkus Reviews · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kirkus-reviews.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kirkusreviews%2Flist-book-lists#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find themed Kirkus lists (best of a genre, seasonal picks) before get_book_list.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kirkusreviews%2Flist-book-lists#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kirkusreviews%2Flist-book-lists#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kirkusreviews/list-book-lists"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kirkusreviews/list-book-lists', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kirkusreviews/list-book-lists", {});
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
	result, err := c.Run(ctx, "kirkusreviews/list-book-lists", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kirkusreviews/list-book-lists` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number.  |

## Details

This API returns paginated editorial book lists from Kirkus Reviews, ordered from newest to oldest. Each entry provides the list title, identifier, slug, canonical website URL, and sample preview titles. It accepts an optional 1-based page number.

### Use cases

- Discover newly published themed reading lists such as genre highlights or seasonal previews.
- Obtain list slugs and identifiers to query complete book collections via the book list endpoint.
- Display curated editorial recommendations within a reader app or library catalog interface.
- Track and archive recurring annual or best-of collections published by Kirkus Reviews.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kirkusreviews/list-book-lists" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page number. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "next_page": 2,
  "observed_at_ms": 1798475591592,
  "page": 1,
  "results": [
    {
      "list_id": "5542",
      "preview_titles": [
        "PURE OX"
      ],
      "slug": "most-anticipated-fiction-2027",
      "title": "The Most Anticipated Fiction of 2027",
      "url": "https://www.kirkusreviews.com/book-lists/most-anticipated-fiction-2027/"
    }
  ],
  "source_url": "https://www.kirkusreviews.com/book-lists/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `page` | The current 1-based page number of the returned result set. |
| `next_page` | The 1-based page number for the next page of results, or null if no further pages exist. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the list data was captured. |
| `source_url` | The source webpage URL for the directory of book lists. |
| `results[]` | An array containing editorial book list records. |
| `results[].list_id` | The unique numerical identifier string assigned to the editorial book list. |
| `results[].title` | The editorial headline or title of the book list. |
| `results[].slug` | The URL-friendly slug used to identify the list. |
| `results[].url` | The canonical URL to the full book list on the Kirkus Reviews website. |
| `results[].preview_titles[]` | An array of book title strings highlighted as samples within the list. |

### Notes

- Pagination is controlled using the 1-based integer `page` parameter, returning 10 lists per page.
- Inspect the `next_page` field to determine if further pages exist for subsequent requests.
- Pass the returned `slug` into [kirkusreviews/get-book-list](get-book-list.md) to retrieve the complete inventory of titles within a specific list.
- Data comes from Kirkus Reviews and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kirkusreviews/list-book-lists.json`](../../../catalog/models/kirkusreviews/list-book-lists.json) · Store page: https://www.sandbase.ai/model/kirkusreviews/list-book-lists
