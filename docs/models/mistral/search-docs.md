# Mistral AI Documentation Search API: pricing, parameters and code examples

`mistral/search-docs` · data API · Mistral AI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mistral-ai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mistral%2Fsearch-docs#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding relevant Mistral AI documentation pages before fetching full content with get_doc.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mistral%2Fsearch-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mistral%2Fsearch-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mistral/search-docs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mistral/search-docs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mistral/search-docs", {});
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
	result, err := c.Run(ctx, "mistral/search-docs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mistral/search-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum docs pages to return (default 25, max 100).  |
| `query` | string |  | Optional words that must all start a word in the page; case, punctuation and plural s are ignored, so finish_reason, finish reason and finish reasons are equivalent (e.g. structured output, rate limits, finish_reason).…  |
| `offset` | number |  | Zero-based pagination offset (default 0).  |
| `section` | string |  | Optional case-insensitive section heading filter (e.g. Models and inference, Admin overview).  |
| `search_page_text` | boolean |  | Also search full page text even when titles, paths or summaries already match (default false). Page text is searched automatically when nothing in the index matches. Body matches are listed after index matches.  |

## Details

This API searches the official Mistral AI documentation across all sections, including API references, guides, and model specifications. It accepts an optional text query, section filter, full-text search flag, and pagination limits. It returns matching document metadata, URLs, matched locations, and text snippets.

### Use cases

- Find relevant documentation paths before retrieving full page contents using mistral/get-doc.
- Look up specific API response parameters like finish_reason across full documentation text.
- Filter documentation pages by functional section such as Admin overview or Models and inference.
- Discover cookbook tutorials and implementation guides for structured outputs or agents.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mistral/search-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum docs pages to return (default 25, max 100). |
| `offset` | number | No | Zero-based pagination offset (default 0). |
| `query` | string | No | Optional words that must all start a word in the page; case, punctuation and plural s are ignored, so finish_reason, finish reason and finish reasons are equivalent (e.g. structured output, rate limits, finish_reason). Title and path matches come first, then summary matches, then page text matches ranked by exact phrase hits. |
| `search_page_text` | boolean | No | Also search full page text even when titles, paths or summaries already match (default false). Page text is searched automatically when nothing in the index matches. Body matches are listed after index matches. |
| `section` | string | No | Optional case-insensitive section heading filter (e.g. Models and inference, Admin overview). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body_searched": false,
  "item_count": 25,
  "items": [
    {
      "description": "Understand how the Admin Panel organizes your Organization, Workspaces, and members, and where to manage access, usage, and policies.",
      "doc_url": "https://docs.mistral.ai/admin",
      "markdown_url": "https://docs.mistral.ai/admin.md",
      "matched_in": null,
      "path": "admin",
      "section": "Admin overview",
      "snippet": null,
      "title": "Admin overview"
    }
  ],
  "limit": 25,
  "offset": 0,
  "source_url": "https://docs.mistral.ai/llms.txt",
  "total": 1006
}
```

### Response fields

| Field | Meaning |
|---|---|
| `body_searched` | Boolean indicating whether full page text was searched in addition to titles, paths, and summaries. |
| `item_count` | Integer count of document items returned in the current response page. |
| `items[].title` | The title of the documentation page as a plain string. |
| `items[].path` | Relative URL path of the documentation page, used as an identifier. |
| `items[].doc_url` | Full HTTPS URL linking to the rendered HTML documentation page. |
| `items[].markdown_url` | Full HTTPS URL linking to the raw Markdown version of the document. |
| `items[].matched_in` | Where the search query matched in the document, or null if no search query was provided. |
| `items[].snippet` | Text excerpt showing the query match in context, or null when not searching page body text. |
| `total` | Total number of documentation pages matching the query criteria. |

### Notes

- Use `offset` and `limit` to paginate through results, where `limit` defaults to 25 and cannot exceed 100.
- Words in `query` ignore case, punctuation, and plural forms; terms like `finish_reason` and `finish reasons` match identically.
- Set `search_page_text` to true to search full page contents even when titles or summaries match.
- Use the returned `path` value with [mistral/get-doc](get-doc.md) to retrieve the complete page content.
- Data comes from Mistral AI and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mistral/search-docs.json`](../../../catalog/models/mistral/search-docs.json) · Store page: https://www.sandbase.ai/model/mistral/search-docs
