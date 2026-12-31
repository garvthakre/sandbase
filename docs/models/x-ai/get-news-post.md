# xAI News Post Details API: pricing, parameters and code examples

`x-ai/get-news-post` · data API · xAI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/xai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=x-ai%2Fget-news-post#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To read an xAI announcement such as a model launch, a compute partnership or a Grok Bot change, with its exact date.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=x-ai%2Fget-news-post#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=x-ai%2Fget-news-post#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "x-ai/get-news-post", "slug": "forrester-wave-agentic-development-platforms-2026"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('x-ai/get-news-post', {'slug': 'forrester-wave-agentic-development-platforms-2026'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("x-ai/get-news-post", {
  "slug": "forrester-wave-agentic-development-platforms-2026"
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
	result, err := c.Run(ctx, "x-ai/get-news-post", sandbase.Params{
		"slug": "forrester-wave-agentic-development-platforms-2026",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/x-ai/get-news-post` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a post URL, e.g. https://spacexsi.com/news/anthropic-compute-partnership (x.ai/news URLs also accepted). Pattern: ^https?://.  |
| `slug` | string |  | Post slug, e.g. `grok-4-7`. Pattern: ^[A-Za-z0-9._-]+$.  |
| `max_chars` | number |  | Truncate `content` to this many characters; the whole text is returned when omitted.  |

## Details

This API retrieves the full Markdown content and metadata for an individual xAI news announcement. It requires either the post's URL or its unique slug identifier, with an optional character cap to truncate the returned text. The response includes the post's title, publication date, social preview image, and a structured outline of section headings.

### Use cases

- Track exact release dates and feature details for xAI model launches.
- Ingest announcement articles and technical updates into automated internal newsletters or news feeds.
- Extract article outlines and headings to generate structured executive summaries of company press releases.
- Archive official statements regarding compute partnerships and enterprise platform milestones.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/x-ai/get-news-post" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "forrester-wave-agentic-development-platforms-2026"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Truncate `content` to this many characters; the whole text is returned when omitted. |
| `slug` | string | No | Post slug, e.g. `grok-4-7`. Pattern: ^[A-Za-z0-9._-]+$. |
| `url` | string | No | Alternatively a post URL, e.g. https://spacexsi.com/news/anthropic-compute-partnership (x.ai/news URLs also accepted). Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "canonical_url": "https://grok.com/news/forrester-wave-agentic-development-platforms-2026",
  "chars": 3169,
  "content": "SpaceXSI is a Leader in The Forrester Wave™ for Agentic Development Platforms, Q4 2026. In the report, Forrester writes that “SpaceXSI is a strong fit for en...",
  "date": "2026-12-22",
  "date_text": "22 Dec 2026",
  "description": "The Forrester Wave™ evaluates 11 vendors on the strength of their current offering, their strategy, and customer feedback.",
  "image_url": "https://media.x.ai/v1/custom/grok-marketing-site/og-image-9f39cc03.png",
  "observed_at_ms": 1798477918449,
  "outline": [
    {
      "anchor": "the-platform-around-the-model",
      "level": 2,
      "text": "The platform around the model"
    }
  ],
  "slug": "forrester-wave-agentic-development-platforms-2026",
  "subtitle": "The Forrester Wave™ evaluates 11 vendors on the strength of their current offering, their strategy, and customer feedback.",
  "title": "SpaceXSI named a Leader in the Forrester Wave™ for Agentic Development Platforms",
  "truncated": false,
  "url": "https://grok.com/news/forrester-wave-agentic-development-platforms-2026"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `canonical_url` | The canonical web URL of the news post. |
| `chars` | The total character count of the returned body text. |
| `content` | The full body of the post formatted as Markdown, including headings, paragraphs, lists, and tables. |
| `date` | The publication date in ISO 8601 YYYY-MM-DD format. |
| `image_url` | Direct URL to the social media preview image associated with the post. |
| `outline[]` | A list of section headings appearing in the post. |
| `outline[].level` | The heading level as an integer, where 2 corresponds to an H2 tag. |
| `outline[].text` | The display text of the heading. |
| `truncated` | Boolean flag indicating whether the content was truncated due to the max_chars parameter. |

### Notes

- Provide either `slug` or `url` to identify the post; URLs from both `spacexsi.com/news/` and `x.ai/news/` domains are accepted.
- If `max_chars` is provided, `content` is cut off at that character limit and `truncated` evaluates to `true`.
- Requesting an invalid or unrecognized slug returns a `not_found` error.
- To find available article slugs and URLs, query [x-ai/list-news](list-news.md).
- Data comes from xAI and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/x-ai/get-news-post.json`](../../../catalog/models/x-ai/get-news-post.json) · Store page: https://www.sandbase.ai/model/x-ai/get-news-post
