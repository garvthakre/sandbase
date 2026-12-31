# ChatGPT and Codex Docs Page Directory API: pricing, parameters and code examples

`learn-chatgpt/list-pages` · data API · ChatGPT and Codex docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/chatgpt-and-codex-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=learn-chatgpt%2Flist-pages#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List and search ChatGPT and Codex documentation pages by group or keyword. Retrieve page titles, descriptions, slugs, and direct URLs with pagination.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=learn-chatgpt%2Flist-pages#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=learn-chatgpt%2Flist-pages#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "learn-chatgpt/list-pages"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('learn-chatgpt/list-pages', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("learn-chatgpt/list-pages", {});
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
	result, err := c.Run(ctx, "learn-chatgpt/list-pages", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/learn-chatgpt/list-pages` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Words that must all appear in title, description, slug or group (case-insensitive).  |
| `group` | string |  | Exact group name, case-insensitive (see groups in any result).  |
| `limit` | number |  | Limit.  |
| `offset` | number |  | Offset.  |

## Details

This API lists and filters pages from the ChatGPT and Codex documentation index, including page titles, URLs, slugs, descriptions, and category groups. It accepts optional filter parameters such as search keywords, exact group names, and pagination offsets.

### Use cases

- List all documentation pages within a specific category, such as Agent Configuration or Plugins.
- Discover the full list of available documentation groups across ChatGPT and Codex guides.
- Retrieve page slugs and direct Markdown URLs for fetching specific documentation files.
- Filter the documentation index by keyword across titles, slugs, groups, and descriptions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/learn-chatgpt/list-pages" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `group` | string | No | Exact group name, case-insensitive (see groups in any result). |
| `limit` | number | No | Limit. |
| `offset` | number | No | Offset. |
| `q` | string | No | Words that must all appear in title, description, slug or group (case-insensitive). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 50,
  "groups": [
    "Documentation sets"
  ],
  "matched": 225,
  "next_offset": 50,
  "observed_at_ms": 1798475169565,
  "pages": [
    {
      "description": "Single-file Markdown export of ChatGPT and Codex guides and references.",
      "group": "Documentation sets",
      "markdown_url": null,
      "slug": null,
      "title": "Combined ChatGPT docs",
      "url": "https://learn.chatgpt.com/docs/llms-full.txt"
    }
  ],
  "query": {
    "group": null,
    "limit": 50,
    "offset": 0,
    "q": null
  },
  "source_url": "https://learn.chatgpt.com/docs/llms.txt",
  "total_pages": 225
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of documentation pages returned in the current response page. |
| `groups[]` | Name of an available documentation category group. |
| `matched` | The total number of documentation pages matching the query filters. |
| `next_offset` | The offset value to provide in the next request to fetch the subsequent page of results. |
| `observed_at_ms` | Timestamp when the documentation index was recorded, in Unix epoch milliseconds. |
| `pages[].title` | The display title of the documentation page. |
| `pages[].slug` | The URL slug identifier for the page, or null if the resource is an index file. |
| `pages[].url` | The full HTTP URL to the documentation page or file. |
| `pages[].markdown_url` | The direct URL to the raw Markdown version of the page, or null if unavailable. |
| `total_pages` | The total number of documentation pages available across all groups. |

### Notes

- Use `offset` and `limit` to paginate through results, utilizing `next_offset` from the response for the next page.
- Filtering by `group` requires an exact match (case-insensitive); invalid groups return a not_found error.
- The `q` parameter searches case-insensitively across the title, description, slug, and group fields, requiring all specified words to match.
- To retrieve the full content of a discovered page, pass its slug to [learn-chatgpt/get-page](get-page.md).
- Data comes from ChatGPT and Codex docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/learn-chatgpt/list-pages.json`](../../../catalog/models/learn-chatgpt/list-pages.json) · Store page: https://www.sandbase.ai/model/learn-chatgpt/list-pages
