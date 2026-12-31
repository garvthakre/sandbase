# MDN Web Docs Blog Post Details API: pricing, parameters and code examples

`developer-mozilla/get-blog-post` · data API · MDN Web Docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mdn-web-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=developer-mozilla%2Fget-blog-post#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read a post found with list_blog_posts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=developer-mozilla%2Fget-blog-post#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=developer-mozilla%2Fget-blog-post#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "developer-mozilla/get-blog-post", "slug": "introducing-mdn-mcp-server"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('developer-mozilla/get-blog-post', {'slug': 'introducing-mdn-mcp-server'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("developer-mozilla/get-blog-post", {
  "slug": "introducing-mdn-mcp-server"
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
	result, err := c.Run(ctx, "developer-mozilla/get-blog-post", sandbase.Params{
		"slug": "introducing-mdn-mcp-server",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/developer-mozilla/get-blog-post` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A full MDN blog post URL (`https://developer.mozilla.org/en-US/blog/<slug>/`).  |
| `slug` | string |  | Post slug from list_blog_posts, e.g. `introducing-mdn-mcp-server`. Give either `slug` or `url`. Pattern: ^[A-Za-z0-9_.-]+$.  |
| `max_chars` | number |  | Cap on the total characters of section content returned. Sections past the cap are dropped and `truncated` is true.  |
| `content_format` | string |  | How prose sections are returned: `markdown` (converted from the site's HTML, links made absolute), `text` (plain text) or `html` (the site's HTML as served).  |

## Details

This API retrieves a single MDN Web Docs blog post, returning its metadata, author information, table of contents, and article sections. It requires either the post's `slug` or full `url`, with optional parameters to specify the prose format and cap the returned character count.

### Use cases

- Loading the full article text for an entry found through the blog post index.
- Rendering MDN blog articles in custom interfaces or e-readers using structured Markdown or HTML.
- Extracting sectioned article text for ingestion into retrieval-augmented generation (RAG) pipelines.
- Displaying post navigation widgets using previous and next post metadata.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/developer-mozilla/get-blog-post" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "introducing-mdn-mcp-server"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `content_format` | string | No | How prose sections are returned: `markdown` (converted from the site's HTML, links made absolute), `text` (plain text) or `html` (the site's HTML as served). |
| `max_chars` | number | No | Cap on the total characters of section content returned. Sections past the cap are dropped and `truncated` is true. |
| `slug` | string | No | Post slug from list_blog_posts, e.g. `introducing-mdn-mcp-server`. Give either `slug` or `url`. Pattern: ^[A-Za-z0-9_.-]+$. |
| `url` | string | No | A full MDN blog post URL (`https://developer.mozilla.org/en-US/blog/<slug>/`). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "author": {
    "avatar_url": "https://developer.mozilla.org/en-US/blog/author/mdn-team/avatar.svg",
    "link": null,
    "name": "The MDN Team"
  },
  "content_format": "markdown",
  "date": "2026-06-15T00:00:00.000Z",
  "description": "MDN's MCP server brings MDN's documentation and browser compatibility data directly into your editor or IDE, giving your LLM or coding agent access to accura...",
  "image": {
    "alt": "A headline Introducing MDN MCP server above a terminal window titled Light-dark CSS function for images, showing a prompt asking how to use the light-dark() ...",
    "creator": null,
    "source": null,
    "url": "https://developer.mozilla.org/en-US/blog/introducing-mdn-mcp-server/featured.png"
  },
  "keywords": [
    "mdn"
  ],
  "mdn_url": "/en-US/blog/introducing-mdn-mcp-server/",
  "next": null,
  "observed_at_ms": 1798442787430,
  "previous": {
    "slug": "mdn-front-end-deep-dive",
    "title": "Under the hood of MDN's new frontend"
  },
  "read_time_minutes": 4,
  "sections": [
    {
      "bcd_query": null,
      "content": "We're excited to announce the release of the [MDN MCP server](https://developer.mozilla.org/en-US/mcp). [MCP (Model Context Protocol)](https://modelcontextpr...",
      "id": null,
      "is_h3": false,
      "specifications": null,
      "title": null,
      "type": "prose"
    }
  ],
  "slug": "introducing-mdn-mcp-server",
  "source_url": "https://developer.mozilla.org/en-US/blog/introducing-mdn-mcp-server/index.json",
  "sponsored": false,
  "title": "Introducing the MDN MCP server",
  "toc": [
    {
      "id": "why_we_built_the_mdn_mcp",
      "text": "Why we built the MDN MCP"
    }
  ],
  "truncated": false,
  "url": "https://developer.mozilla.org/en-US/blog/introducing-mdn-mcp-server/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The title of the blog post. |
| `date` | Publication date in ISO 8601 UTC format. |
| `author.name` | The display name of the article author or team. |
| `read_time_minutes` | Estimated reading time in minutes. |
| `sections[].content` | The prose content of the section, formatted as markdown, plain text, or HTML. |
| `sections[].id` | The HTML anchor ID for the section, or null for introductory sections. |
| `toc[].text` | The heading text for an entry in the table of contents. |
| `truncated` | Boolean indicating whether sections were omitted due to the `max_chars` limit. |
| `previous.slug` | The slug of the preceding blog post, or null if none exists. |

### Notes

- Provide either `slug` or `url` to identify the post; slugs can be retrieved with [developer-mozilla/list-blog-posts](list-blog-posts.md).
- The `content_format` parameter controls section output and accepts `markdown`, `text`, or `html`.
- If `max_chars` is specified, any sections exceeding the character limit are dropped and `truncated` is set to `true`.
- Data comes from MDN Web Docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/developer-mozilla/get-blog-post.json`](../../../catalog/models/developer-mozilla/get-blog-post.json) · Store page: https://www.sandbase.ai/model/developer-mozilla/get-blog-post
