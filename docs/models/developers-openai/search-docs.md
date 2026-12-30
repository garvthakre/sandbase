# OpenAI developer docs Search Docs API: pricing, parameters and code examples

`developers-openai/search-docs` · data API · OpenAI developer docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openai-developer-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=developers-openai%2Fsearch-docs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find which OpenAI docs page or section answers a question before reading it with get_page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=developers-openai%2Fsearch-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=developers-openai%2Fsearch-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "developers-openai/search-docs", "query": "structured outputs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('developers-openai/search-docs', {'query': 'structured outputs'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("developers-openai/search-docs", {
  "query": "structured outputs"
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
	result, err := c.Run(ctx, "developers-openai/search-docs", sandbase.Params{
		"query": "structured outputs",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/developers-openai/search-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `site` | string |  | api (default): developers.openai.com and platform.openai.com hits; all: every host the server indexes.  |
| `limit` | number |  | Hits requested from the server (default 10). Filtering by site can return fewer.  |
| `query` | string | yes | Search text, e.g. structured outputs or prompt caching.  |
| `cursor` | string |  | next_cursor from a previous call with the same query and limit.  |

## Details

This API searches OpenAI's developer documentation, guides, and cookbook examples for matching keywords. It returns a ranked list of hits containing page URLs, section anchors, document hierarchy titles, and pagination tokens. Requests require a search query string and accept optional parameters for result limits, pagination cursor, and site filtering.

### Use cases

- Locating documentation and guide sections for specific capabilities such as structured outputs or prompt caching.
- Finding relevant OpenAI cookbook implementation examples by keyword.
- Identifying the exact documentation page URL to retrieve before requesting full markdown with [developers-openai/get-page](get-page.md).
- Expanding searches to include ChatGPT and Codex reference documentation across all indexed hosts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/developers-openai/search-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "structured outputs"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor from a previous call with the same query and limit. |
| `limit` | number | No | Hits requested from the server (default 10). Filtering by site can return fewer. |
| `query` | string | Yes | Search text, e.g. structured outputs or prompt caching. |
| `site` | string | No | api (default): developers.openai.com and platform.openai.com hits; all: every host the server indexes. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 8,
  "next_cursor": "eyJwYWdlIjoxLCJvZmZzZXRzIjpbMF0sImhpdHNQZXJJbmRleCI6MTB9",
  "observed_at_ms": 1798475017403,
  "page": 0,
  "query": "structured outputs",
  "results": [
    {
      "anchor": null,
      "host": "developers.openai.com",
      "page_url": "https://developers.openai.com/cookbook/examples/multimodal/grounded_spatial_reasoning_layouts",
      "rank": 1,
      "snippet": null,
      "title": "Evaluate a floor plan with vision and Structured Outputs",
      "type": "lvl1",
      "url": "https://developers.openai.com/cookbook/examples/multimodal/grounded_spatial_reasoning_layouts"
    }
  ],
  "site": "api",
  "skipped": 2,
  "total_hits": 114
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of search results returned in the current response. |
| `next_cursor` | An opaque base64-encoded string used as the cursor parameter to fetch the next page of results. |
| `total_hits` | The total number of documentation items matching the search query across the index. |
| `results[].title` | The title of the page or section, often formatted with breadcrumb separators representing section hierarchy. |
| `results[].url` | The full destination URL for the result, including anchor fragments when pointing to subheadings. |
| `results[].anchor` | The HTML fragment identifier for deep linking into a specific section, or null for page-level hits. |
| `results[].rank` | The 1-based relevance rank assigned to this search hit. |
| `results[].type` | The heading hierarchy level of the result, such as lvl1 for page titles or lvl3 for nested headings. |

### Notes

- Pagination is handled via cursors: pass the returned next_cursor into the cursor parameter of subsequent calls with matching query and limit values.
- The site parameter defaults to 'api', restricting results to developers.openai.com and platform.openai.com; pass 'all' to include learn.chatgpt.com documentation.
- Pair this endpoint with [developers-openai/get-page](get-page.md) to retrieve the full markdown content of any discovered page_url.
- Data comes from OpenAI developer docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/developers-openai/search-docs.json`](../../../catalog/models/developers-openai/search-docs.json) · Store page: https://www.sandbase.ai/model/developers-openai/search-docs
