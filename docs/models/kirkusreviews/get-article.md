# Kirkus Reviews Article Details API: pricing, parameters and code examples

`kirkusreviews/get-article` · data API · Kirkus Reviews · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kirkus-reviews.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kirkusreviews%2Fget-article#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read a Kirkus news, awards, interview or feature article from a pasted /news-and-features/articles/ link.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kirkusreviews%2Fget-article#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kirkusreviews%2Fget-article#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kirkusreviews/get-article", "url": "https://www.kirkusreviews.com/news-and-features/articles/winners-of-the-2026-national-book-awards-revealed/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kirkusreviews/get-article', {'url': 'https://www.kirkusreviews.com/news-and-features/articles/winners-of-the-2026-national-book-awards-revealed/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kirkusreviews/get-article", {
  "url": "https://www.kirkusreviews.com/news-and-features/articles/winners-of-the-2026-national-book-awards-revealed/"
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
	result, err := c.Run(ctx, "kirkusreviews/get-article", sandbase.Params{
		"url": "https://www.kirkusreviews.com/news-and-features/articles/winners-of-the-2026-national-book-awards-revealed/",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kirkusreviews/get-article` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Kirkus article URL: https://www.kirkusreviews.com/news-and-features/articles/<slug>/.  |

## Details

The Kirkus Reviews Get Article API retrieves the full content and metadata for an editorial piece published on Kirkus Reviews. It requires the complete web URL of a Kirkus news, interview, or feature article. The returned data includes the article headline, author byline, section categorization, publication and modification dates, lead image link, and body copy.

### Use cases

- Ingest book award announcements and literary news into an internal industry monitoring feed.
- Display Kirkus author interviews and features alongside book records in a digital library catalog.
- Parse structured article paragraphs for automated text summarization and editorial research.
- Archive historical literary journalism by capturing article text, images, and modification timestamps.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kirkusreviews/get-article" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.kirkusreviews.com/news-and-features/articles/winners-of-the-2026-national-book-awards-revealed/"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Kirkus article URL: https://www.kirkusreviews.com/news-and-features/articles/<slug>/. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "author": "Tom Beer",
  "headline": "Winners of the 2026 National Book Awards Revealed",
  "image_url": "https://d2i1eo516w03f2.cloudfront.net/blog/lead_art/Screenshot_2026-11-18_at_10.42.58PM_1_1.jpg",
  "modified": {
    "iso": "2026-11-18",
    "text": "Nov. 18, 2026, 10:53 p.m."
  },
  "observed_at_ms": 1798475579429,
  "paragraphs": [
    "The winners of the 2026 National Book Awards were announced Wednesday evening at a ceremony in New York hosted by Kyle MacLachlan, the actor and author known..."
  ],
  "published": {
    "iso": "2026-11-18",
    "text": "Nov. 18, 2026, midnight"
  },
  "section": "Awards",
  "text": "The winners of the 2026 National Book Awards were announced Wednesday evening at a ceremony in New York hosted by Kyle MacLachlan, the actor and author known...",
  "url": "https://www.kirkusreviews.com/news-and-features/articles/winners-of-the-2026-national-book-awards-revealed/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `headline` | The primary title of the news or feature article. |
| `author` | The name of the writer who authored the article. |
| `section` | The editorial category or desk under which the article was published, such as Awards. |
| `image_url` | The direct URL pointing to the article's lead header or banner image. |
| `published.iso` | The original publication date formatted as an ISO 8601 date string (YYYY-MM-DD). |
| `modified.text` | The most recent modification timestamp displayed in human-readable text format. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the article data was retrieved. |
| `paragraphs[]` | A list of strings representing the individual paragraph blocks that make up the article body. |
| `text` | The full plain-text content of the article. |
| `url` | The canonical Kirkus Reviews URL for the retrieved article. |

### Notes

- The request parameter `url` must follow the format `https://www.kirkusreviews.com/news-and-features/articles/<slug>/`.
- Dates are returned as nested objects containing both standard `iso` date strings and human-readable `text` strings.
- To look up individual book critiques rather than feature articles, use [kirkusreviews/get-review](get-review.md).
- Data comes from Kirkus Reviews and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kirkusreviews/get-article.json`](../../../catalog/models/kirkusreviews/get-article.json) · Store page: https://www.sandbase.ai/model/kirkusreviews/get-article
