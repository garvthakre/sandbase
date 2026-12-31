# ElevenLabs Help Article Content API: pricing, parameters and code examples

`elevenlabs/get-help-article` · data API · ElevenLabs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/elevenlabs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=elevenlabs%2Fget-help-article#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get Markdown content, category details, and character counts for ElevenLabs Help Center articles by article ID or URL, with an optional character limit.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=elevenlabs%2Fget-help-article#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=elevenlabs%2Fget-help-article#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "elevenlabs/get-help-article", "id": "product/studio/studio/how-do-i-export-a-studio-project-to-in-audio"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('elevenlabs/get-help-article', {'id': 'product/studio/studio/how-do-i-export-a-studio-project-to-in-audio'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("elevenlabs/get-help-article", {
  "id": "product/studio/studio/how-do-i-export-a-studio-project-to-in-audio"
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
	result, err := c.Run(ctx, "elevenlabs/get-help-article", sandbase.Params{
		"id": "product/studio/studio/how-do-i-export-a-studio-project-to-in-audio",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/elevenlabs/get-help-article` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | Page id from search_help_articles, e.g. account/general/what-are-credits.  |
| `url` | string |  | Alternatively the page URL, e.g. https://elevenlabs.io/docs/help-center/account/general/what-are-credits. Pattern: ^https?://.  |
| `max_chars` | number |  | Truncate `content`; whole text when omitted.  |

## Details

This API retrieves the full Markdown content and metadata of a specific ElevenLabs Help Center article. Requests accept either the article's unique path identifier or its full web URL, with an optional character limit to truncate the text. It returns the title, structured category and section details, raw character counts, and the body content.

### Use cases

- Read the full answer to an ElevenLabs support question discovered through a search endpoint.
- Pull detailed product explanations, such as credit usage rules, into customer support workflows.
- Fetch Markdown documentation for offline viewing or knowledge base ingestion.
- Retrieve truncated article previews for display inside support widgets or chatbots.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/elevenlabs/get-help-article" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "product/studio/studio/how-do-i-export-a-studio-project-to-in-audio"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | No | Page id from search_help_articles, e.g. account/general/what-are-credits. |
| `max_chars` | number | No | Truncate `content`; whole text when omitted. |
| `url` | string | No | Alternatively the page URL, e.g. https://elevenlabs.io/docs/help-center/account/general/what-are-credits. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": {
    "id": "product",
    "name": "Product",
    "url": "https://elevenlabs.io/docs/help-center/product"
  },
  "chars": 1807,
  "content": "Before exporting your audiobook to InAudio, you need to create your audiobook in Studio. This includes selecting the voices you want to use, arranging the co...",
  "created_at": null,
  "edited_at": null,
  "id": "product/studio/studio/how-do-i-export-a-studio-project-to-in-audio",
  "labels": [],
  "locale": null,
  "markdown_url": "https://elevenlabs.io/docs/help-center/product/studio/studio/how-do-i-export-a-studio-project-to-in-audio.md",
  "observed_at_ms": 1798477906102,
  "section": {
    "id": "product/studio/studio",
    "name": "Studio",
    "url": "https://elevenlabs.io/docs/help-center/product/studio/studio"
  },
  "title": "How do I export a Studio project to InAudio?",
  "truncated": false,
  "updated_at": null,
  "url": "https://elevenlabs.io/docs/help-center/product/studio/studio/how-do-i-export-a-studio-project-to-in-audio",
  "vote_count": null,
  "vote_sum": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique path identifier of the Help Center article, such as 'product/studio/studio/how-do-i-export-a-studio-project-to-in-audio'. |
| `title` | The headline title of the Help Center article. |
| `content` | The full or truncated text body of the article formatted as Markdown. |
| `chars` | The total number of characters present in the returned article content. |
| `truncated` | A boolean indicating whether the content was truncated according to the max_chars parameter. |
| `category.name` | The display name of the high-level category the article belongs to. |
| `section.name` | The display name of the specific section containing the article. |
| `url` | The canonical web URL of the article on the ElevenLabs Help Center. |
| `markdown_url` | The direct URL to the raw Markdown version of the article. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the article content was observed. |

### Notes

- You can look up articles using the `id` string returned by [elevenlabs/search-help-articles](search-help-articles.md) or by providing the full HTTP/HTTPS `url`.
- Legacy numeric IDs from help.elevenlabs.io are deprecated and will return a `not_found` error.
- Setting `max_chars` truncates the `content` field to the specified limit and flags `truncated` as true; omit the parameter to receive the full article text.
- Data comes from ElevenLabs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/elevenlabs/get-help-article.json`](../../../catalog/models/elevenlabs/get-help-article.json) · Store page: https://www.sandbase.ai/model/elevenlabs/get-help-article
