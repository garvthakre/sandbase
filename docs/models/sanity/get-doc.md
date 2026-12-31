# Sanity Documentation Page Content API: pricing, parameters and code examples

`sanity/get-doc` · data API · Sanity Documentation · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sanity-documentation.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sanity%2Fget-doc#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Get full Markdown content, document titles, and structured headings for any Sanity documentation page by passing a page path or URL slug.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sanity%2Fget-doc#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sanity%2Fget-doc#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sanity/get-doc", "slug": "content-lake/how-queries-work"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sanity/get-doc', {'slug': 'content-lake/how-queries-work'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sanity/get-doc", {
  "slug": "content-lake/how-queries-work"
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
	result, err := c.Run(ctx, "sanity/get-doc", sandbase.Params{
		"slug": "content-lake/how-queries-work",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sanity/get-doc` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `slug` | string | yes | Doc path or full Sanity docs URL (e.g. content-lake/how-queries-work, groq, https://www.sanity.io/docs/content-lake/how-queries-work).  |

## Details

This API retrieves the full Markdown content, title, and structured headings for a single Sanity documentation page. It requires a `slug` parameter, provided either as a documentation path or as a full documentation URL.

### Use cases

- Supplying raw Markdown documentation to LLMs or vector databases for retrieval-augmented generation (RAG).
- Displaying Sanity syntax and guide content inside developer tooling or IDE extensions.
- Extracting document headings to construct custom navigation trees or tables of contents.
- Archiving and offline caching of technical reference specifications such as GROQ syntax guides.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sanity/get-doc" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "content-lake/how-queries-work"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | Yes | Doc path or full Sanity docs URL (e.g. content-lake/how-queries-work, groq, https://www.sanity.io/docs/content-lake/how-queries-work). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content": "> For AI agents: the complete Sanity documentation index is available at [https://www.sanity.io/docs/llms.txt](https://www.sanity.io/docs/llms.txt).\n\n# How G...",
  "headings": [
    "How GROQ queries work"
  ],
  "md_url": "https://www.sanity.io/docs/content-lake/how-queries-work.md",
  "slug": "content-lake/how-queries-work",
  "title": "How GROQ queries work",
  "url": "https://www.sanity.io/docs/content-lake/how-queries-work"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `content` | Full documentation page content formatted as a Markdown string. |
| `headings` | Array of heading strings extracted from the document in reading order. |
| `headings[]` | An individual section heading string. |
| `md_url` | Direct URL pointing to the raw Markdown file on Sanity's documentation server. |
| `slug` | Relative path identifier for the documentation page. |
| `title` | Main title of the documentation page. |
| `url` | Public web URL for viewing the page in a browser. |

### Notes

- The `slug` parameter accepts relative paths (such as `content-lake/how-queries-work`) or complete URLs (such as `https://www.sanity.io/docs/content-lake/how-queries-work`).
- To discover available document slugs, query [sanity/search-section-docs](search-section-docs.md) or browse sections using [sanity/list-doc-sections](list-doc-sections.md).
- Markdown content preserves standard syntax, including code blocks, callouts, and markdown links.
- Data comes from Sanity Documentation and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sanity/get-doc.json`](../../../catalog/models/sanity/get-doc.json) · Store page: https://www.sandbase.ai/model/sanity/get-doc
