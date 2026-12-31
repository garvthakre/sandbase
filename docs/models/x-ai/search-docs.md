# xAI Documentation Search Results API: pricing, parameters and code examples

`x-ai/search-docs` · data API · xAI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/xai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=x-ai%2Fsearch-docs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find the docs.grok.com page for a Grok API topic (prompt caching, function calling, structured outputs, Batch API, rate limits, voice, Imagine) before reading it with get_page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=x-ai%2Fsearch-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=x-ai%2Fsearch-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "x-ai/search-docs", "query": "prompt caching"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('x-ai/search-docs', {'query': 'prompt caching'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("x-ai/search-docs", {
  "query": "prompt caching"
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
	result, err := c.Run(ctx, "x-ai/search-docs", sandbase.Params{
		"query": "prompt caching",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/x-ai/search-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum results (default 5).  |
| `query` | string | yes | Keyword or phrase, e.g. `prompt caching`.  |

## Details

This API searches official Grok API documentation on docs.grok.com and returns matching pages ranked by relevance. Each result provides the page title, category, URL path, and a matching text excerpt or summary. The request requires a `query` string and accepts an optional `limit` parameter.

### Use cases

- Find documentation page paths for Grok API features like prompt caching or structured outputs before reading them with get-page.
- Discover cookbook recipes and practical code examples for multi-turn conversations and error handling.
- Identify target URLs and topic categories for building automated developer documentation assistants.
- Search API references for specific error codes, limits, and configuration options.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/x-ai/search-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "prompt caching"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum results (default 5). |
| `query` | string | Yes | Keyword or phrase, e.g. `prompt caching`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "limit": 5,
  "observed_at_ms": 1798475087592,
  "query": "prompt caching",
  "results": [
    {
      "category": "Run in production",
      "path": "developers/advanced-api-usage/prompt-caching",
      "rank": 1,
      "snippet": "Prompt caching",
      "title": "Prompt caching",
      "url": "https://docs.grok.com/developers/advanced-api-usage/prompt-caching"
    }
  ],
  "source_url": "https://docs.grok.com/llms.txt"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of search results returned in the response. |
| `limit` | The maximum number of results requested, defaulting to 5. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the search query was processed. |
| `query` | The search term or phrase submitted in the request. |
| `results[].rank` | Relevance ranking of the result, beginning at 1 for the strongest match. |
| `results[].title` | The display title of the matching documentation page or section. |
| `results[].category` | The broader documentation section grouping the page, such as 'Run in production' or 'Cookbook'. |
| `results[].path` | The relative path of the page on docs.grok.com. |
| `results[].url` | The complete URL pointing to the documentation page. |
| `results[].snippet` | A text excerpt around the matched keyword or the page description. |

### Notes

- Use the returned `path` with [x-ai/get-page](get-page.md) to fetch the full markdown content of any document.
- The default result limit is 5, but you can pass an integer `limit` to retrieve more or fewer results.
- If the primary documentation search server times out, results fall back to searching titles and descriptions in the llms.txt site index.
- Data comes from xAI and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/x-ai/search-docs.json`](../../../catalog/models/x-ai/search-docs.json) · Store page: https://www.sandbase.ai/model/x-ai/search-docs
