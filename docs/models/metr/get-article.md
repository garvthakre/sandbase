# METR Article Content API: pricing, parameters and code examples

`metr/get-article` · data API · METR · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/metr.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=metr%2Fget-article#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Reading full structured text and citations from a specific metr.org evaluation report, blog post, or note URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=metr%2Fget-article#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=metr%2Fget-article#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "metr/get-article", "url": "https://metr.org/evaluations/gpt-5-report/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('metr/get-article', {'url': 'https://metr.org/evaluations/gpt-5-report/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("metr/get-article", {
  "url": "https://metr.org/evaluations/gpt-5-report/"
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
	result, err := c.Run(ctx, "metr/get-article", sandbase.Params{
		"url": "https://metr.org/evaluations/gpt-5-report/",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/metr/get-article` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Full https://metr.org/... URL or root-relative path.  |

## Details

This API retrieves the parsed textual content and metadata of a specific publication from metr.org. It accepts a complete page URL or a root-relative path and returns the title, summary description, section headings, and extracted body text.

### Use cases

- Ingesting the full text of AI model evaluation reports into a local database or vector search index.
- Extracting document headings to programmatically generate structured outlines or tables of contents.
- Summarizing METR research notes and announcements using automated language model pipelines.
- Fetching full article text following link discovery from RSS or feed aggregation tools.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/metr/get-article" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://metr.org/evaluations/gpt-5-report/"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Full https://metr.org/... URL or root-relative path. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body_text": "Note on independence: This evaluation was conducted under a standard NDA. Due to the sensitive information shared with METR as part of this evaluation, OpenA...",
  "description": "We evaluate whether GPT-5 poses significant catastrophic risks via AI self-improvement, rogue replication, or sabotage of AI labs. We conclude that this seem...",
  "headings": [
    "Executive Summary"
  ],
  "title": "Details about METR's evaluation of OpenAI GPT-5",
  "url": "https://metr.org/evaluations/gpt-5-report/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `url` | The resolved canonical URL of the retrieved article or report. |
| `title` | The primary title of the document. |
| `description` | A short summary or abstract describing the contents of the page. |
| `headings` | A list of section header strings extracted from the article body. |
| `headings[]` | A single section header title appearing in the document outline. |
| `body_text` | The continuous plain text content extracted from the body of the article. |

### Notes

- The input `url` parameter accepts either an absolute URL starting with `https://metr.org/` or a site-relative path such as `/evaluations/gpt-5-report/`.
- Target article URLs can be discovered using [metr/list-evaluations](list-evaluations.md), [metr/list-notes](list-notes.md), or [metr/list-feed](list-feed.md).
- Extracted `body_text` contains plain text without HTML markup or Markdown formatting tags.
- Data comes from METR and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/metr/get-article.json`](../../../catalog/models/metr/get-article.json) · Store page: https://www.sandbase.ai/model/metr/get-article
