# OpenArt AI Art & Prompt Catalog Article Details API: pricing, parameters and code examples

`openart/get-article` · data API · OpenArt AI Art & Prompt Catalog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openart-ai-art-prompt-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openart%2Fget-article#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Reading a specific OpenArt blog article, workflow tutorial, or prompt guide.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openart%2Fget-article#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openart%2Fget-article#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openart/get-article", "slug": "how-to-make-animated-cartoon-videos-with-claude"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openart/get-article', {'slug': 'how-to-make-animated-cartoon-videos-with-claude'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openart/get-article", {
  "slug": "how-to-make-animated-cartoon-videos-with-claude"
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
	result, err := c.Run(ctx, "openart/get-article", sandbase.Params{
		"slug": "how-to-make-animated-cartoon-videos-with-claude",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/openart/get-article` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full openart.ai blog URL (e.g. 'https://openart.ai/blog/ai-music-video-prompts/').  |
| `slug` | string |  | Article slug under /blog/ (e.g. 'ai-music-video-prompts').  |

## Details

This API retrieves content and structured metadata for a single OpenArt blog post, tutorial, or prompt guide. It extracts article details, including the clean body text, headings, publication dates, and author information. Requests require either the article slug or the full OpenArt blog URL.

### Use cases

- Archiving tutorials and prompt guides from OpenArt into an internal knowledge base.
- Ingesting cleaned AI workflow articles into an AI text-generation or RAG pipeline.
- Displaying external AI art guides alongside model definitions fetched via [openart/get-model](get-model.md).
- Extracting structured heading outlines and metadata for automated content analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openart/get-article" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "how-to-make-animated-cartoon-videos-with-claude"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | No | Article slug under /blog/ (e.g. 'ai-music-video-prompts'). |
| `url` | string | No | Full openart.ai blog URL (e.g. 'https://openart.ai/blog/ai-music-video-prompts/'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "article_section": "Creator Tutorials",
  "author": "Sameer Sohail",
  "body": "These AI cartoon prompts show you how to make an animated cartoon video with Claude and OpenArt. Claude writes the prompts, and OpenArt makes the pictures an...",
  "date_modified": "2026-12-28T15:25:12.681Z",
  "date_published": "2026-12-28T00:00:00.000Z",
  "description": "Copy Dan Kieft’s AI cartoon prompts for Claude and OpenArt. Get masterful cartoon prompts for characters, scenes, and painted 3D, needle felt, and claymation...",
  "faqs": [],
  "headings": [
    "TL;DR"
  ],
  "headline": "AI Cartoon Prompts: How to Make Animated Cartoon Videos with Claude",
  "slug": "how-to-make-animated-cartoon-videos-with-claude",
  "url": "https://openart.ai/blog/how-to-make-animated-cartoon-videos-with-claude/",
  "word_count": 7386
}
```

### Response fields

| Field | Meaning |
|---|---|
| `headline` | The main title of the article. |
| `author` | The name of the article's author. |
| `article_section` | The category or topic section the article belongs to. |
| `body` | The clean text content of the article body. |
| `headings[]` | An ordered list of subheadings extracted from the article. |
| `date_published` | The original publication date and time in ISO 8601 format. |
| `date_modified` | The date and time the article was last updated in ISO 8601 format. |
| `word_count` | The total number of words in the article body. |
| `url` | The canonical full URL of the blog post. |

### Notes

- Articles can be retrieved using either the article path string in 'slug' or the complete web address in 'url'.
- Dates in 'date_published' and 'date_modified' are returned as ISO 8601 UTC timestamp strings.
- Articles containing references to specific diffusion checkpoints can be paired with [openart/get-model](get-model.md) to inspect model parameters.
- Data comes from OpenArt AI Art & Prompt Catalog and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openart/get-article.json`](../../../catalog/models/openart/get-article.json) · Store page: https://www.sandbase.ai/model/openart/get-article
