# Kirkus Reviews Author Bibliography API: pricing, parameters and code examples

`kirkusreviews/get-author` · data API · Kirkus Reviews · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kirkus-reviews.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kirkusreviews%2Fget-author#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Every Kirkus review of one author's books.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kirkusreviews%2Fget-author#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kirkusreviews%2Fget-author#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kirkusreviews/get-author", "url": "https://www.kirkusreviews.com/author/brian-herbert/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kirkusreviews/get-author', {'url': 'https://www.kirkusreviews.com/author/brian-herbert/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kirkusreviews/get-author", {
  "url": "https://www.kirkusreviews.com/author/brian-herbert/"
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
	result, err := c.Run(ctx, "kirkusreviews/get-author", sandbase.Params{
		"url": "https://www.kirkusreviews.com/author/brian-herbert/",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kirkusreviews/get-author` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Kirkus author URL: https://www.kirkusreviews.com/author/<slug>/.  |

## Details

This API retrieves an author's profile details and a list of their Kirkus-reviewed books. It requires a full Kirkus author URL containing the target author's slug. The response returns metadata for each reviewed title, including review links, publication dates, genres, and Kirkus Star designations.

### Use cases

- Compile a complete bibliography of an author's titles reviewed by Kirkus.
- Identify which books by a specific author received a Kirkus Star.
- Map out frequent co-authors and collaborative works across a writer's catalog.
- Extract review URLs to queue full review lookups for an author's entire backlist.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kirkusreviews/get-author" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.kirkusreviews.com/author/brian-herbert/"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Kirkus author URL: https://www.kirkusreviews.com/author/<slug>/. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "books": [
    {
      "authors": [
        {
          "name": "Brian Herbert",
          "slug": "brian-herbert"
        }
      ],
      "cover_url": "https://d1fd687oe6a92y.cloudfront.net/img/user-media/titles/title/cover/adb62c59a8ed4aa6a85e46a3071c8f12/9780765332547.jpg.200x0_q85_autocrop.webp",
      "genre": "SCIENCE FICTION & FANTASY",
      "kirkus_id": "2000133009",
      "kirkus_star": false,
      "pub_date": {
        "iso": "2014-07-08",
        "text": "July 8, 2014"
      },
      "title": "THE LITTLE GREEN BOOK OF CHAIRMAN RAHMA",
      "url": "https://www.kirkusreviews.com/book-reviews/brian-herbert/little-green-book-of-chairman-rahma/"
    }
  ],
  "name": "Brian Herbert",
  "observed_at_ms": 1798478134716,
  "slug": "brian-herbert",
  "url": "https://www.kirkusreviews.com/author/brian-herbert/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The full name of the author. |
| `slug` | The URL slug identifying the author on Kirkus. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the page data was captured. |
| `books[].title` | The title of the reviewed book. |
| `books[].kirkus_id` | The unique internal Kirkus identifier for the title. |
| `books[].kirkus_star` | Boolean indicating whether the book was awarded a Kirkus Star for exceptional merit. |
| `books[].genre` | The primary genre category assigned to the book. |
| `books[].pub_date.iso` | The publication date of the book formatted as YYYY-MM-DD. |
| `books[].url` | The full URL to the Kirkus review page for the book. |
| `books[].authors[].slug` | The URL slug for an individual author or co-author listed on the book. |

### Notes

- The request must contain a valid Kirkus author URL matching the format https://www.kirkusreviews.com/author/<slug>/.
- Author slugs can be discovered using [search_books](search-books.md) or [get_review](get-review.md).
- Each entry in the books list includes co-authors if the work was written collaboratively.
- Data comes from Kirkus Reviews and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kirkusreviews/get-author.json`](../../../catalog/models/kirkusreviews/get-author.json) · Store page: https://www.sandbase.ai/model/kirkusreviews/get-author
