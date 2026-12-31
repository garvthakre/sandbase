# Kirkus Reviews Book Review Details API: pricing, parameters and code examples

`kirkusreviews/get-review` · data API · Kirkus Reviews · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kirkus-reviews.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kirkusreviews%2Fget-review#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read what Kirkus said about a book, whether it was starred, or its publication details.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kirkusreviews%2Fget-review#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kirkusreviews%2Fget-review#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kirkusreviews/get-review", "url": "https://www.kirkusreviews.com/book-reviews/brian-herbert/the-winds-of-dune/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kirkusreviews/get-review', {'url': 'https://www.kirkusreviews.com/book-reviews/brian-herbert/the-winds-of-dune/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kirkusreviews/get-review", {
  "url": "https://www.kirkusreviews.com/book-reviews/brian-herbert/the-winds-of-dune/"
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
	result, err := c.Run(ctx, "kirkusreviews/get-review", sandbase.Params{
		"url": "https://www.kirkusreviews.com/book-reviews/brian-herbert/the-winds-of-dune/",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kirkusreviews/get-review` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Kirkus review URL: https://www.kirkusreviews.com/book-reviews/<author>/<title>/ or /audiobook-reviews/<author>/<title>/.  |

## Details

This endpoint returns the complete Kirkus review and publishing metadata for a specific book or audiobook. It requires a full Kirkus review URL as input.

### Use cases

- Displaying editorial review blurbs and pull quotes on an online bookstore page.
- Checking whether a specific book received a Kirkus Star.
- Enriching catalog records with official publisher, page count, and ISBN data.
- Ingesting full-text professional book reviews for literary research and media monitoring.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kirkusreviews/get-review" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.kirkusreviews.com/book-reviews/brian-herbert/the-winds-of-dune/"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Kirkus review URL: https://www.kirkusreviews.com/book-reviews/<author>/<title>/ or /audiobook-reviews/<author>/<title>/. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "authors": [
    {
      "name": "Brian Herbert",
      "slug": "brian-herbert"
    }
  ],
  "categories": [
    {
      "name": "SCIENCE FICTION",
      "path": "fiction/science-fiction"
    }
  ],
  "cover_url": "https://d1fd687oe6a92y.cloudfront.net/img/user-media/titles/title/cover/fd214bc4a81d4322a510c17e0bce177c/9780765322722.jpg.300x0_q85_autocrop.webp",
  "duration": null,
  "isbn": "9780765322722",
  "isbn_text": "978-0-765-32272-2",
  "kind": "book",
  "kirkus_id": "2000086055",
  "kirkus_issue": {
    "iso": "2009-07-01",
    "text": "July 1, 2009"
  },
  "kirkus_star": false,
  "observed_at_ms": 1798478134401,
  "other_details": [],
  "page_count": 512,
  "pub_date": {
    "iso": "2009-08-04",
    "text": "Aug. 4, 2009"
  },
  "publisher": "Tor",
  "pull_quote": "Slim pickings, even for Dune fanatics.",
  "review_paragraphs": [
    "With all the main events of Frank Herbert's Dune universe now in the bag, all that remains is for his team of successors ( Paul of Dune , 2008, etc.) to fill..."
  ],
  "review_posted_online": {
    "iso": "2010-05-19",
    "text": "May 19, 2010"
  },
  "review_text": "With all the main events of Frank Herbert's Dune universe now in the bag, all that remains is for his team of successors ( Paul of Dune , 2008, etc.) to fill...",
  "subtitle": null,
  "title": "THE WINDS OF DUNE",
  "url": "https://www.kirkusreviews.com/book-reviews/brian-herbert/the-winds-of-dune/",
  "verdict": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `authors[].name` | Full name of the book or audiobook author. |
| `kirkus_star` | Boolean flag indicating whether the review was awarded a Kirkus Star. |
| `pull_quote` | The closing verdict or highlighted pull quote summarizing the review. |
| `review_text` | The complete published review text as a single continuous string. |
| `review_paragraphs[]` | Individual text paragraphs that make up the complete review. |
| `isbn` | Standard unhyphenated ISBN string for the reviewed edition. |
| `page_count` | Total number of pages in the reviewed print edition as an integer, or null for audiobooks. |
| `pub_date.iso` | Book publication date formatted as an ISO 8601 date string (YYYY-MM-DD). |
| `categories[].name` | Editorial genre or topic category assigned to the review. |

### Notes

- The `url` parameter must be a full Kirkus review link beginning with `https://www.kirkusreviews.com/book-reviews/` or `/audiobook-reviews/`.
- Review links can be discovered dynamically using [kirkusreviews/search-books](search-books.md) or [kirkusreviews/list-books](list-books.md).
- Fields such as `duration` and `page_count` vary by format; audiobooks return a `duration` while print titles return `page_count`.
- Data comes from Kirkus Reviews and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kirkusreviews/get-review.json`](../../../catalog/models/kirkusreviews/get-review.json) · Store page: https://www.sandbase.ai/model/kirkusreviews/get-review
