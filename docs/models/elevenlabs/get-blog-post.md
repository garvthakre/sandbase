# ElevenLabs Blog Post Content API: pricing, parameters and code examples

`elevenlabs/get-blog-post` · data API · ElevenLabs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/elevenlabs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=elevenlabs%2Fget-blog-post#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get ElevenLabs blog post content and structured metadata in Markdown by submitting an article slug or full URL, with optional character limits.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=elevenlabs%2Fget-blog-post#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=elevenlabs%2Fget-blog-post#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "elevenlabs/get-blog-post", "slug": "transcribe-long-audio-video-files"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('elevenlabs/get-blog-post', {'slug': 'transcribe-long-audio-video-files'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("elevenlabs/get-blog-post", {
  "slug": "transcribe-long-audio-video-files"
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
	result, err := c.Run(ctx, "elevenlabs/get-blog-post", sandbase.Params{
		"slug": "transcribe-long-audio-video-files",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/elevenlabs/get-blog-post` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a post URL, e.g. https://elevenlabs.io/blog/voice-conversion. Pattern: ^https?://.  |
| `slug` | string |  | Post slug, e.g. `voice-conversion›.  |
| `max_chars` | number |  | Truncate `content›; whole text when omitted.  |

## Details

The ElevenLabs Get Blog Post API retrieves the complete content and metadata of a single blog post published on elevenlabs.io. It requires either the article's URL path slug or its full URL as an input. The response includes structured metadata, author details, and the post body converted to Markdown.

### Use cases

- Read technical guides or product announcements published by ElevenLabs directly in Markdown format.
- Ingest new ElevenLabs blog content into a local knowledge base or search index.
- Display ElevenLabs release articles and tutorials within an internal dashboard or documentation portal.
- Track publication and revision timestamps for specific ElevenLabs educational resources.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/elevenlabs/get-blog-post" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "transcribe-long-audio-video-files"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Truncate `content›; whole text when omitted. |
| `slug` | string | No | Post slug, e.g. `voice-conversion›. |
| `url` | string | No | Alternatively a post URL, e.g. https://elevenlabs.io/blog/voice-conversion. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "authors": [
    "Jack Limebear"
  ],
  "category": "resources",
  "chars": 16676,
  "content": "Transcribing long audio and video files raises several concerns, including file sizes, duration limits, network timeouts, context preservation, and cost. Whe...",
  "description": "File limits, async jobs, webhooks and batching: how to transcribe long audio files and video clips with a speech to text API. Options for very large files.",
  "modified": "2026-12-23T18:44:34.587Z",
  "observed_at_ms": 1798477903622,
  "published": "2026-12-23T18:30:00.000Z",
  "slug": "transcribe-long-audio-video-files",
  "title": "How to transcribe long audio and video files with an API",
  "truncated": false,
  "url": "https://elevenlabs.io/blog/transcribe-long-audio-video-files"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The main headline of the blog post as a string. |
| `description` | A brief summary or SEO meta description of the article. |
| `content` | The full body text of the article converted into Markdown format. |
| `category` | The category classification assigned to the post, such as resources. |
| `authors[]` | The list of author names credited on the article. |
| `published` | The original publication date and time in ISO 8601 UTC format. |
| `modified` | The last updated date and time in ISO 8601 UTC format. |
| `chars` | The total character count of the full article content. |
| `truncated` | A boolean indicating whether the content field was cut short by the max_chars parameter. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the blog post data was recorded. |

### Notes

- You can identify the target article using either the `slug` parameter (e.g., `transcribe-long-audio-video-files`) or a full `url` starting with http:// or https://.
- Use `max_chars` to truncate the returned `content` string; if omitted, the full Markdown text is returned.
- Requests for URLs or slugs that do not correspond to an existing blog post return a `not_found` error.
- To discover available article slugs before calling this endpoint, query [elevenlabs/list-blog-posts](list-blog-posts.md).
- Data comes from ElevenLabs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/elevenlabs/get-blog-post.json`](../../../catalog/models/elevenlabs/get-blog-post.json) · Store page: https://www.sandbase.ai/model/elevenlabs/get-blog-post
