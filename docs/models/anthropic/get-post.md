# Anthropic Post Content API: pricing, parameters and code examples

`anthropic/get-post` · data API · Anthropic · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/anthropic.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=anthropic%2Fget-post#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To read the full text of an Anthropic post, such as building-effective-agents (workflows versus autonomous agents), demystifying-evals-for-ai-agents, infrastructure-noise, advanced-tool-use (tool search and deferred…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=anthropic%2Fget-post#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=anthropic%2Fget-post#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "anthropic/get-post", "slug": "building-effective-agents"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('anthropic/get-post', {'slug': 'building-effective-agents'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("anthropic/get-post", {
  "slug": "building-effective-agents"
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
	result, err := c.Run(ctx, "anthropic/get-post", sandbase.Params{
		"slug": "building-effective-agents",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/anthropic/get-post` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Post URL, e.g. https://www.anthropic.com/research/building-effective-agents (old /engineering/ URLs work). A `#anchor` selects that section. Pattern: ^https?://.  |
| `slug` | string |  | Post slug as listed by list_posts, e.g. `building-effective-agents`. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]*$.  |
| `section` | string |  | Heading text or anchor (case-insensitive) whose subtree to return, e.g. `When (and when not) to use agents` or `when-and-when-not-to-use-agents`.  |
| `category` | string |  | Section of `slug`: `engineering` (default; the site redirects these to /research/), `news` or `research`.  |
| `max_chars` | number |  | Truncate `content` to this many characters; the full text is returned when omitted.  |

## Details

Returns the full content and metadata of an Anthropic engineering, news, or research post as clean Markdown. Requests accept either a post slug or a full URL, with optional parameters to filter by heading section or cap the character count.

### Use cases

- Extract the full Markdown body and code samples of technical articles like Building Effective Agents.
- Fetch a specific section of a long article by providing its heading text or anchor tag.
- Retrieve article outlines and metadata such as tags, teams, and publication dates for content indexing.
- Preview post summaries and truncated introductory text for research aggregators or reading lists.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/anthropic/get-post" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "building-effective-agents"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Section of `slug`: `engineering` (default; the site redirects these to /research/), `news` or `research`. |
| `max_chars` | number | No | Truncate `content` to this many characters; the full text is returned when omitted. |
| `section` | string | No | Heading text or anchor (case-insensitive) whose subtree to return, e.g. `When (and when not) to use agents` or `when-and-when-not-to-use-agents`. |
| `slug` | string | No | Post slug as listed by list_posts, e.g. `building-effective-agents`. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]*$. |
| `url` | string | No | Post URL, e.g. https://www.anthropic.com/research/building-effective-agents (old /engineering/ URLs work). A `#anchor` selects that section. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "article_type": "research",
  "authors": [],
  "chars": 20027,
  "content": "*Note: Much of the tooling landscape described in this post has changed since December 2024. For our current approach, see* [***how we built Claude Managed A...",
  "observed_at_ms": 1798442707154,
  "outline": [
    {
      "anchor": "what-are-agents",
      "level": 2,
      "text": "What are agents?"
    }
  ],
  "published_on": "2024-12-19",
  "section": null,
  "slug": "building-effective-agents",
  "summary": "We've worked with dozens of teams building LLM agents across industries. Consistently, the most successful implementations use simple, composable patterns ra...",
  "tags": [
    "Agents"
  ],
  "teams": [
    "Engineering"
  ],
  "title": "Building effective agents",
  "truncated": false,
  "updated_at": "2026-10-09T06:34:08Z",
  "url": "https://www.anthropic.com/research/building-effective-agents"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The headline of the post as a plain string. |
| `content` | The body of the article or selected section formatted as Markdown. |
| `chars` | The total character count of the returned Markdown content. |
| `truncated` | A boolean indicating whether the content was cut short by the max_chars parameter. |
| `published_on` | The date the post was first published, in YYYY-MM-DD format. |
| `updated_at` | An ISO 8601 timestamp representing when the post was last modified. |
| `outline[].level` | The heading level in the document hierarchy, such as 2 for an H2 element. |
| `outline[].anchor` | The URL slug identifier for linking directly to the heading. |
| `tags[]` | A topical category assigned to the post. |
| `teams[]` | The organizational team credited with authoring or publishing the post. |

### Notes

- Identify posts using a `slug` discovered via [anthropic/list-posts](list-posts.md) or by passing a full Anthropic `url`.
- To target a subsection, supply the heading text or anchor via the `section` parameter, or append `#anchor` to the request `url`.
- Requests return `not_found` for invalid slugs, nonexistent section headings, or posts that redirect off the blog domain.
- Data comes from Anthropic and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/anthropic/get-post.json`](../../../catalog/models/anthropic/get-post.json) · Store page: https://www.sandbase.ai/model/anthropic/get-post
