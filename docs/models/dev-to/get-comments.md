# DEV Community Article Comments API: pricing, parameters and code examples

`dev-to/get-comments` · data API · DEV Community · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dev-community.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dev-to%2Fget-comments#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get hierarchical comment threads for any dev.to article by passing an article ID, full article URL, or an author username and slug.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dev-to%2Fget-comments#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dev-to%2Fget-comments#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dev-to/get-comments", "url": "https://dev.to/arshtechpro/orca-explained-the-agent-development-environment-for-running-ai-coding-agents-in-parallel-440n"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dev-to/get-comments', {'url': 'https://dev.to/arshtechpro/orca-explained-the-agent-development-environment-for-running-ai-coding-agents-in-parallel-440n'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dev-to/get-comments", {
  "url": "https://dev.to/arshtechpro/orca-explained-the-agent-development-environment-for-running-ai-coding-agents-in-parallel-440n"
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
	result, err := c.Run(ctx, "dev-to/get-comments", sandbase.Params{
		"url": "https://dev.to/arshtechpro/orca-explained-the-agent-development-environment-for-running-ai-coding-agents-in-parallel-440n",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dev-to/get-comments` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Article URL, e.g. https://dev.to/arshtechpro/orca-explained-the-agent-development-environment-for-running-ai-coding-agents-in-parallel-440n. Organization URLs (https://dev.to/aws-builders/...) work the same way.…  |
| `slug` | string |  | Article slug (the URL's second segment); use with username instead of url.  |
| `username` | string |  | User or organization handle (the URL's first segment); use with slug instead of url.  |
| `article_id` | number |  | Forem article id (get_article's or list_articles' id); saves one request.  |

## Details

This API returns the discussion thread for a single dev.to article, with comments flattened in hierarchical thread order so parents precede their replies. It requires an article target, provided as a full URL, a numeric article ID, or an author username paired with an article slug.

### Use cases

- Extract reader questions and author replies to index community troubleshooting tips.
- Monitor user feedback and questions on newly published technical posts.
- Archive discussion threads alongside article text for developer knowledge bases.
- Analyze reader engagement and sentiment across an organization's published articles.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dev-to/get-comments" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://dev.to/arshtechpro/orca-explained-the-agent-development-environment-for-running-ai-coding-agents-in-parallel-440n"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `article_id` | number | No | Forem article id (get_article's or list_articles' id); saves one request. |
| `slug` | string | No | Article slug (the URL's second segment); use with username instead of url. |
| `url` | string | No | Article URL, e.g. https://dev.to/arshtechpro/orca-explained-the-agent-development-environment-for-running-ai-coding-agents-in-parallel-440n. Organization URLs (https://dev.to/aws-builders/...) work the same way. Pattern: ^https?://. |
| `username` | string | No | User or organization handle (the URL's first segment); use with slug instead of url. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "article_id": 4697838,
  "article_url": "https://dev.to/arshtechpro/orca-explained-the-agent-development-environment-for-running-ai-coding-agents-in-parallel-440n",
  "comments": [
    {
      "author": {
        "name": "Minh Tran",
        "username": "minhtran83"
      },
      "body": "Orca won't solve it. That is normal git conflict problem. You need to split your tasks independent enough to run in parallel, otherwise it is a critical task",
      "created_at": "2026-09-27T00:40:29Z",
      "depth": 0,
      "id": "3fmfh",
      "parent_id": null,
      "url": "https://dev.to/minhtran83/comment/3fmfh"
    }
  ],
  "count": 1,
  "observed_at_ms": 1798476409371
}
```

### Response fields

| Field | Meaning |
|---|---|
| `article_id` | The unique numeric identifier of the dev.to article. |
| `article_url` | The full web URL of the article being commented on. |
| `count` | The total number of comments returned in the response. |
| `comments[].id` | The alphanumeric identifier for the individual comment. |
| `comments[].parent_id` | The identifier of the parent comment, or null for top-level comments. |
| `comments[].depth` | The nesting level of the comment in the thread, starting at 0 for root comments. |
| `comments[].body` | The comment content formatted as light Markdown. |
| `comments[].created_at` | The publication date and time formatted as an ISO 8601 UTC timestamp. |
| `comments[].author.username` | The dev.to username of the comment author, or null if the account was deleted. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the comment data was collected. |

### Notes

- You can target an article using its full `url`, a combination of `username` and `slug`, or directly via `article_id`.
- Providing `article_id` directly avoids an initial lookup request; IDs can be obtained from [dev-to/get-article](get-article.md) or [dev-to/list-articles](list-articles.md).
- Comments written by deleted user accounts return a `null` value for the `author` object.
- Comments are flattened in thread order, meaning child replies immediately follow their respective parent comments.
- Data comes from DEV Community and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dev-to/get-comments.json`](../../../catalog/models/dev-to/get-comments.json) · Store page: https://www.sandbase.ai/model/dev-to/get-comments
