# DEV Community Article Details API: pricing, parameters and code examples

`dev-to/get-article` · data API · DEV Community · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dev-community.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dev-to%2Fget-article#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When given a dev.to article link (https://dev.to/{user}/{slug}, including organization paths like https://dev.to/aws-builders/...) and you need its text or metadata.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dev-to%2Fget-article#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dev-to%2Fget-article#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dev-to/get-article", "url": "https://dev.to/arshtechpro/orca-explained-the-agent-development-environment-for-running-ai-coding-agents-in-parallel-440n"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dev-to/get-article', {'url': 'https://dev.to/arshtechpro/orca-explained-the-agent-development-environment-for-running-ai-coding-agents-in-parallel-440n'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dev-to/get-article", {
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
	result, err := c.Run(ctx, "dev-to/get-article", sandbase.Params{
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

Same call via the path form: `POST /v1/api/dev-to/get-article` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Article URL, e.g. https://dev.to/arshtechpro/orca-explained-the-agent-development-environment-for-running-ai-coding-agents-in-parallel-440n. Organization URLs (https://dev.to/aws-builders/...) work the same way.…  |
| `slug` | string |  | Article slug (the URL's second segment); use with username instead of url.  |
| `username` | string |  | User or organization handle (the URL's first segment); use with slug instead of url.  |
| `max_chars` | number |  | Truncate content to this many characters; the full body is returned when omitted.  |

## Details

This API retrieves metadata and the full Markdown body for a single DEV Community (dev.to) article. It requires either a complete article URL or a matching username and slug pair. An optional character limit can be provided to truncate the returned content.

### Use cases

- Ingesting dev.to article text and tags into a technical search index or documentation library.
- Displaying formatted article previews with author profiles and reading times in a developer dashboard.
- Extracting raw Markdown post content for automated text summarization or translation pipelines.
- Monitoring article engagement metrics such as reaction counts and comment totals over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dev-to/get-article" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://dev.to/arshtechpro/orca-explained-the-agent-development-environment-for-running-ai-coding-agents-in-parallel-440n"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Truncate content to this many characters; the full body is returned when omitted. |
| `slug` | string | No | Article slug (the URL's second segment); use with username instead of url. |
| `url` | string | No | Article URL, e.g. https://dev.to/arshtechpro/orca-explained-the-agent-development-environment-for-running-ai-coding-agents-in-parallel-440n. Organization URLs (https://dev.to/aws-builders/...) work the same way. Pattern: ^https?://. |
| `username` | string | No | User or organization handle (the URL's first segment); use with slug instead of url. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "author": {
    "name": "ArshTechPro",
    "username": "arshtechpro"
  },
  "canonical_url": "https://dev.to/arshtechpro/orca-explained-the-agent-development-environment-for-running-ai-coding-agents-in-parallel-440n",
  "chars": 7802,
  "comments_count": 2,
  "content": "If you use Claude Code, Codex, or another AI coding agent in your terminal, you have probably hit this wall: the agent is busy on one task, you want to start...",
  "cover_image": "https://media2.dev.to/dynamic/image/width=1000,height=420,fit=cover,gravity=auto,format=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fupload...",
  "description": "If you use Claude Code, Codex, or another AI coding agent in your terminal, you have probably hit...",
  "edited_at": "2026-09-20T06:04:46Z",
  "id": 4697838,
  "language": "en",
  "observed_at_ms": 1798476405609,
  "organization": null,
  "published_at": "2026-09-20T06:00:36Z",
  "reactions_count": 25,
  "reading_time_minutes": 5,
  "tags": [
    "ai"
  ],
  "title": "Orca: The Agent Development Environment for Running AI Coding Agents in Parallel",
  "truncated": false,
  "url": "https://dev.to/arshtechpro/orca-explained-the-agent-development-environment-for-running-ai-coding-agents-in-parallel-440n"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique integer identifier for the article. |
| `title` | Headline of the article. |
| `content` | Full article body formatted as Markdown. |
| `author.username` | DEV Community handle of the post's author. |
| `published_at` | Publication timestamp in ISO 8601 format. |
| `tags[]` | Topic tag assigned to the article. |
| `reactions_count` | Total count of user reactions on the article. |
| `reading_time_minutes` | Estimated reading time expressed in minutes. |
| `truncated` | Boolean flag indicating if the content field was truncated by max_chars. |

### Notes

- Provide either url or both username and slug; standard user URLs and organization URLs (such as dev.to/aws-builders/...) are both supported.
- Set max_chars to limit the length of the returned content string; check truncated to verify if the output was cut short.
- To retrieve reader discussions for an article, query [dev-to/get-comments](get-comments.md).
- To find article URLs or slugs across the platform, use [dev-to/list-articles](list-articles.md).
- Data comes from DEV Community and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dev-to/get-article.json`](../../../catalog/models/dev-to/get-article.json) · Store page: https://www.sandbase.ai/model/dev-to/get-article
