# Railway Blog Post Details API: pricing, parameters and code examples

`railway/get-blog-post` · data API · Railway · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/railway.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=railway%2Fget-blog-post#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To read a Railway blog post in full, such as an incident report, an engineering deep dive or a launch announcement.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=railway%2Fget-blog-post#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=railway%2Fget-blog-post#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "railway/get-blog-post", "slug": "railway-express-release"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('railway/get-blog-post', {'slug': 'railway-express-release'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("railway/get-blog-post", {
  "slug": "railway-express-release"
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
	result, err := c.Run(ctx, "railway/get-blog-post", sandbase.Params{
		"slug": "railway-express-release",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/railway/get-blog-post` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a post URL, e.g. https://blog.railway.com/p/railway-cdn. Pattern: ^https?://.  |
| `slug` | string |  | Post slug, e.g. `railway-cdn`.  |
| `max_chars` | number |  | Cut `content` to this many characters. The whole document is returned when omitted.  |

## Details

The Railway Get Blog Post API retrieves the complete content and metadata of a Railway blog article formatted in Markdown. It requires either the post's slug or its full URL as an input identifier. An optional character limit can be provided to truncate the returned content.

### Use cases

- Read the full Markdown text of an engineering deep dive or company announcement.
- Display article metadata such as author, publish date, and category in a feed reader.
- Generate a table of contents for an article using the structured outline headings.
- Ingest product release posts into an internal documentation or knowledge base.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/railway/get-blog-post" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "railway-express-release"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Cut `content` to this many characters. The whole document is returned when omitted. |
| `slug` | string | No | Post slug, e.g. `railway-cdn`. |
| `url` | string | No | Alternatively a post URL, e.g. https://blog.railway.com/p/railway-cdn. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "authors": [
    "Angelo Saraceno"
  ],
  "category": "Company",
  "chars": 12306,
  "content": "# Railway Express: Give the Agents the Whole Cloud\n\nFrom the beginning our mission has been to eliminate friction from the process of shipping ambitious prod...",
  "date": "2026-12-17T20:29:00.000Z",
  "description": "Give your agents their own cloud to build, test, ship, and continuously improve your product.",
  "markdown_url": "https://blog.railway.com/p/railway-express-release.md",
  "observed_at_ms": 1798478067027,
  "outline": [
    {
      "level": 2,
      "text": "Let agents work on your whole product across the full loop"
    }
  ],
  "slug": "railway-express-release",
  "title": "Railway Express: Give the Agents the Whole Cloud",
  "truncated": false,
  "url": "https://blog.railway.com/p/railway-express-release"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The headline of the blog post as a string. |
| `slug` | The unique URL-friendly path identifier for the blog post. |
| `date` | The publication timestamp in ISO 8601 UTC format. |
| `authors[]` | The list of author names who wrote the post. |
| `category` | The category classification assigned to the article, such as 'Company'. |
| `content` | The full body text of the article formatted as Markdown. |
| `chars` | The total character count of the returned body text. |
| `truncated` | A boolean indicating whether the content was cut off by the max_chars parameter. |
| `outline[].level` | The numeric heading depth for an outline entry, such as 2 for H2 or 3 for H3. |
| `outline[].text` | The text content of the heading in the article outline. |

### Notes

- You can discover available article slugs using the [railway/list-blog-posts](list-blog-posts.md) API.
- Provide either `slug` or `url`; URLs must match the `^https?://` pattern.
- Set `max_chars` to truncate the `content` field to a specific length, which will toggle `truncated` to `true`.
- Requests for unknown or invalid post slugs return a `not_found` error.
- Data comes from Railway and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/railway/get-blog-post.json`](../../../catalog/models/railway/get-blog-post.json) · Store page: https://www.sandbase.ai/model/railway/get-blog-post
