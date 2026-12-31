# Higgsfield Blog Post Content API: pricing, parameters and code examples

`higgsfield/get-blog-post` · data API · Higgsfield · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/higgsfield.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=higgsfield%2Fget-blog-post#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get Markdown text, metadata, headings, and structured FAQs from a Higgsfield blog post URL, with an optional character limit to truncate long content.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=higgsfield%2Fget-blog-post#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=higgsfield%2Fget-blog-post#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "higgsfield/get-blog-post", "url": "https://higgsfield.ai/blog/higgsfield-vs-runway-2026"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('higgsfield/get-blog-post', {'url': 'https://higgsfield.ai/blog/higgsfield-vs-runway-2026'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("higgsfield/get-blog-post", {
  "url": "https://higgsfield.ai/blog/higgsfield-vs-runway-2026"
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
	result, err := c.Run(ctx, "higgsfield/get-blog-post", sandbase.Params{
		"url": "https://higgsfield.ai/blog/higgsfield-vs-runway-2026",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/higgsfield/get-blog-post` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Blog post URL: https://higgsfield.ai/blog/how-we-built-supercomputer or a community post such as https://higgsfield.ai/@kaye_creatives/blogs/my-ai-workflow-skills (www., a trailing slash and query strings are…  |
| `max_chars` | number |  | Cut content to about this many characters at a paragraph or word boundary; omit for the full article.  |

## Details

This API retrieves the full text and metadata of an individual Higgsfield blog post or user community post as Markdown. It accepts a specific post URL and an optional character limit to truncate long articles. The response includes the post title, author, publish timestamp, section headings, Markdown content, and structured FAQ entries.

### Use cases

- Load complete article text and structured FAQ data from a URL discovered via [higgsfield/list-blog-posts](list-blog-posts.md).
- Extract community-authored workflows and prompt guides published under user profile subpaths.
- Parse post headings and reference links to build table-of-contents navigation or bibliographies.
- Fetch truncated article excerpts for preview cards or search result summaries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/higgsfield/get-blog-post" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://higgsfield.ai/blog/higgsfield-vs-runway-2026"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Cut content to about this many characters at a paragraph or word boundary; omit for the full article. |
| `url` | string | Yes | Blog post URL: https://higgsfield.ai/blog/how-we-built-supercomputer or a community post such as https://higgsfield.ai/@kaye_creatives/blogs/my-ai-workflow-skills (www., a trailing slash and query strings are accepted). Other higgsfield.ai pages such as /guides/ are refused. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "author": "Higgsfield",
  "chars": 9843,
  "community": false,
  "content": "Higgsfield and Runway both sell monthly credit plans and run many of the same third-party video models. Higgsfield is the AI platform for creative and video ...",
  "description": "Higgsfield vs Runway: compare plans, credits, shared models like Kling 4.5 Preview and Seedance 2.6, cost per clip, tools, and how to switch.",
  "faq": [
    {
      "answer": "Higgsfield offers Free, Starter at $19, Plus at $59, and Ultra at $129 a month. Runway offers Free, Standard at $15, Pro at $35, and Max at $95 a month for i...",
      "question": "What plans do Higgsfield and Runway offer?"
    }
  ],
  "headings": [
    "What Do Higgsfield and Runway Plans Include?"
  ],
  "links": [
    {
      "text": "Higgsfield pricing",
      "url": "https://higgsfield.ai/pricing"
    }
  ],
  "observed_at_ms": 1798477897689,
  "published_at": "2026-12-27T19:00:00Z",
  "reading_minutes": 8,
  "slug": "higgsfield-vs-runway-2026",
  "title": "Higgsfield vs Runway: Plans, Models, and How to Switch",
  "truncated": false,
  "url": "https://higgsfield.ai/blog/higgsfield-vs-runway-2026"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `author` | The display name of the article author or organization. |
| `community` | A boolean indicating whether the post is a community blog post written by a user rather than Higgsfield. |
| `content` | The body text of the article formatted as Markdown, excluding images, video elements, and embedded widgets. |
| `faq[].question` | The text of a question listed in the post's FAQ section. |
| `faq[].answer` | The corresponding response text for the FAQ question. |
| `headings[]` | A list of section header strings extracted from the article body. |
| `published_at` | The publication date and time formatted as an ISO 8601 UTC timestamp. |
| `reading_minutes` | The estimated reading duration in minutes. |
| `truncated` | A boolean flag indicating whether the content was cut off according to the requested max_chars parameter. |

### Notes

- Only URLs following the format `higgsfield.ai/blog/POST` or `higgsfield.ai/@USER/blogs/POST` are supported; other subpaths such as `/guides/` are rejected.
- Images, videos, and embedded interactive widgets are omitted from the Markdown `content` field.
- Setting `max_chars` truncates `content` at word or paragraph boundaries and sets `truncated` to `true`.
- You can discover post URLs in bulk using [higgsfield/list-blog-posts](list-blog-posts.md).
- Data comes from Higgsfield and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/higgsfield/get-blog-post.json`](../../../catalog/models/higgsfield/get-blog-post.json) · Store page: https://www.sandbase.ai/model/higgsfield/get-blog-post
