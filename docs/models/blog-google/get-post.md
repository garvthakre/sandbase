# News from Google (blog.google) Get Post API: pricing, parameters and code examples

`blog-google/get-post` · data API · News from Google (blog.google) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/news-from-google-blog-google.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=blog-google%2Fget-post#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To read a Google announcement or blog post someone linked from blog.google, such as a Gemini, Pixel, Search or Android launch post, a policy post or a country-edition post, or one section of it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=blog-google%2Fget-post#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=blog-google%2Fget-post#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "blog-google/get-post", "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('blog-google/get-post', {'url': 'https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("blog-google/get-post", {
  "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/"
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
	result, err := c.Run(ctx, "blog-google/get-post", sandbase.Params{
		"url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/blog-google/get-post` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Post URL on blog.google, e.g. https://blog.google/technology/ai/google-gemini-ai/ or https://blog.google/intl/de-de/produkte/suchen-entdecken/gemini-4/. A #anchor selects that section. Pattern: ^https?://.  |
| `section` | string |  | Heading text or anchor (case-insensitive) whose subtree to return, e.g. `introducing-gemini` or `Sophisticated reasoning`.  |
| `max_chars` | number |  | Truncate `content` to this many characters; the full text is returned when omitted.  |

## Details

This API retrieves a single blog post, article, or collection from blog.google as clean Markdown alongside structured metadata. It requires a valid blog.google URL and accepts optional parameters to target a specific section or truncate the body content.

### Use cases

- Extract the full text and metadata of a Google product announcement for summarization or archival.
- Retrieve only a specific subsection of a long release post using a heading anchor.
- Parse structured author details and publication timestamps for tracking official Google communications.
- Extract the heading outline and hero image to generate post previews in content aggregators.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/blog-google/get-post" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Truncate `content` to this many characters; the full text is returned when omitted. |
| `section` | string | No | Heading text or anchor (case-insensitive) whose subtree to return, e.g. `introducing-gemini` or `Sophisticated reasoning`. |
| `url` | string | Yes | Post URL on blog.google, e.g. https://blog.google/technology/ai/google-gemini-ai/ or https://blog.google/intl/de-de/produkte/suchen-entdecken/gemini-4/. A #anchor selects that section. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "abstract": "Gemini 4 Argon delivers frontier performance to help in complex workflows across real-world software engineering, enterprise knowledge work like legal and fi...",
  "authors": [
    {
      "name": "Koray Kavukcuoglu",
      "title": "SVP, Google DeepMind and Chief AI Architect, Google",
      "url": "https://blog.google/authors/koray-kavukcuoglu/"
    }
  ],
  "breadcrumbs": [
    {
      "name": "Innovation & AI",
      "url": "https://blog.google/innovation-and-ai/"
    }
  ],
  "chars": 11416,
  "content": "## Introducing Gemini 4 Argon\n\nToday, we’re announcing our new frontier model, Gemini 4 Argon, which is rolling out to a set of trusted cyber defenders throu...",
  "content_type": "article",
  "description": "Announcing Gemini 4 Argon, our frontier model for real-world coding, enterprise knowledge work, and cyber defense, rolling out soon.",
  "image": "https://storage.googleapis.com/gweb-uniblog-publish-prod/images/g4_30-09-26_key-art_blog.width-1300.png",
  "locale": "en-us",
  "modified": "2026-10-14T13:43:57.730153+00:00",
  "observed_at_ms": 1798442801588,
  "outline": [
    {
      "anchor": "gemini4argon",
      "level": 2,
      "text": "Introducing Gemini 4 Argon"
    }
  ],
  "page_id": 86443,
  "published": "2026-09-30T20:00:00+00:00",
  "section": null,
  "tags": [
    {
      "name": "Gemini models",
      "url": "https://blog.google/products-and-platforms/products/gemini/"
    }
  ],
  "title": "Gemini 4 Argon: our next era of frontier intelligence",
  "truncated": false,
  "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `url` | Canonical URL of the blog.google post. |
| `title` | Headline of the post as plain text. |
| `content` | Body of the post formatted as Markdown, including headings, links, and media captions. |
| `chars` | Total character count of the returned Markdown content. |
| `published` | Initial publication timestamp in ISO 8601 format with UTC offset. |
| `authors[]` | List of post authors with their names, job titles, and profile links. |
| `outline[]` | List of headings in the post, containing the heading level, display text, and anchor slug. |
| `breadcrumbs[]` | Hierarchical category navigation items with section names and URLs. |
| `truncated` | Boolean indicating whether the content was shortened by the max_chars parameter. |
| `image` | URL to the primary hero image associated with the post. |

### Notes

- URLs pointing to section indexes, author archives, or RSS feeds return an error directing you to use [blog-google/list-posts](list-posts.md) instead.
- You can isolate a single section subtree by setting the section parameter or appending a `#anchor` directly to the URL.
- Unknown post URLs or non-existent section anchors return a `not_found` error.
- Data comes from News from Google (blog.google) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/blog-google/get-post.json`](../../../catalog/models/blog-google/get-post.json) · Store page: https://www.sandbase.ai/model/blog-google/get-post
