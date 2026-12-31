# Kirkus Reviews Book List Details API: pricing, parameters and code examples

`kirkusreviews/get-book-list` · data API · Kirkus Reviews · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kirkus-reviews.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kirkusreviews%2Fget-book-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read a Kirkus list such as Best True Crime of 2026.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kirkusreviews%2Fget-book-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kirkusreviews%2Fget-book-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kirkusreviews/get-book-list", "url": "https://www.kirkusreviews.com/book-lists/most-anticipated-fiction-2027/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kirkusreviews/get-book-list', {'url': 'https://www.kirkusreviews.com/book-lists/most-anticipated-fiction-2027/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kirkusreviews/get-book-list", {
  "url": "https://www.kirkusreviews.com/book-lists/most-anticipated-fiction-2027/"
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
	result, err := c.Run(ctx, "kirkusreviews/get-book-list", sandbase.Params{
		"url": "https://www.kirkusreviews.com/book-lists/most-anticipated-fiction-2027/",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kirkusreviews/get-book-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Kirkus list URL: https://www.kirkusreviews.com/book-lists/<slug>/.  |

## Details

Returns the contents and metadata of a curated Kirkus Reviews editorial book list. It requires a single Kirkus book list URL as input. The response includes list details and every featured book in order with authors, cover images, release dates, editorial blurbs, and review links.

### Use cases

- Extracting curated titles and release dates from upcoming or seasonal preview lists.
- Identifying books that earned a Kirkus Star within a specific curated genre list.
- Collecting editorial blurbs to populate reading recommendations in book apps.
- Harvesting review URLs from a list to fetch full reviews via [kirkusreviews/get-review](get-review.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kirkusreviews/get-book-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.kirkusreviews.com/book-lists/most-anticipated-fiction-2027/"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Kirkus list URL: https://www.kirkusreviews.com/book-lists/<slug>/. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "authors": [
        {
          "name": "Mateo Askaripour",
          "slug": "mateo-askaripour"
        }
      ],
      "blurb": "A rueful breakdown of the pitfalls of contemporary publishing and the way a writer keeps hope alive in spite of them.",
      "cover_url": "https://d1fd687oe6a92y.cloudfront.net/img/user-media/titles/title/cover/1d3684830a5d414fa04555719d0f9e67/6e387687ec8d4b1ebb8f998abb993225.jpg.200x0_q85_autoc...",
      "kirkus_id": "2000299536",
      "kirkus_star": true,
      "position": 1,
      "release_date": {
        "iso": "2027-01-05",
        "text": "JAN. 5, 2027"
      },
      "section": "FICTION",
      "title": "PURE OX",
      "url": "https://www.kirkusreviews.com/book-reviews/mateo-askaripour/pure-ox/"
    }
  ],
  "observed_at_ms": 1798478134271,
  "slug": "most-anticipated-fiction-2027",
  "title": "The Most Anticipated Fiction of 2027",
  "url": "https://www.kirkusreviews.com/book-lists/most-anticipated-fiction-2027/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The main headline or title of the editorial book list. |
| `slug` | The URL slug identifier for the book list. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the list data was retrieved. |
| `items[].position` | The 1-based sequential position of the book within the list. |
| `items[].title` | The title of the book. |
| `items[].authors[].name` | The full name of an author or creator credited on the book. |
| `items[].blurb` | The editorial one-line summary or evaluation written by Kirkus editors. |
| `items[].kirkus_star` | True if the book received a Kirkus Star designation, otherwise false. |
| `items[].release_date.iso` | The book release date formatted as an ISO 8601 date string (YYYY-MM-DD). |
| `items[].url` | The full URL to the book's individual Kirkus review page. |

### Notes

- The `url` parameter requires a full Kirkus book list URL matching the pattern `https://www.kirkusreviews.com/book-lists/<slug>/`.
- Valid list URLs can be discovered dynamically using [kirkusreviews/list-book-lists](list-book-lists.md).
- Individual book URLs found in `items[].url` can be queried using [kirkusreviews/get-review](get-review.md) to access the complete review text and catalog details.
- Data comes from Kirkus Reviews and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kirkusreviews/get-book-list.json`](../../../catalog/models/kirkusreviews/get-book-list.json) · Store page: https://www.sandbase.ai/model/kirkusreviews/get-book-list
