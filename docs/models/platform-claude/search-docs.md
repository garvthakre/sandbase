# Claude Developer Platform Docs Topic Search API: pricing, parameters and code examples

`platform-claude/search-docs` · data API · Claude Developer Platform docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/claude-developer-platform-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=platform-claude%2Fsearch-docs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find the official page for a Claude API topic (thinking budgets, sampling parameters, vision, PDF input, tool use, prompt caching, errors) before reading it with get_page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=platform-claude%2Fsearch-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=platform-claude%2Fsearch-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "platform-claude/search-docs", "query": "extended thinking budget_tokens"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('platform-claude/search-docs', {'query': 'extended thinking budget_tokens'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("platform-claude/search-docs", {
  "query": "extended thinking budget_tokens"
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
	result, err := c.Run(ctx, "platform-claude/search-docs", sandbase.Params{
		"query": "extended thinking budget_tokens",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/platform-claude/search-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `kind` | string |  | Only guide pages, API methods or API resources.  |
| `limit` | number |  | Maximum results (default 10).  |
| `query` | string | yes | Keywords or phrase, e.g. `extended thinking budget_tokens`.  |
| `sdk_language` | string |  | Search this SDK's API reference with the guides, e.g. `python`, `typescript`; default is the HTTP reference. Pattern: ^[A-Za-z#+-]+$.  |

## Details

This API searches the official Claude Developer Platform documentation, covering developer guides and API references. It takes a search query with optional filters for document type, result limits, and target SDK languages, and returns ranked search matches. Each result includes the document's title, URL, navigation breadcrumbs, and a contextual text snippet.

### Use cases

- Locate documentation on model capabilities such as vision, tool use, prompt caching, and thinking budgets.
- Find relevant API reference pages for specific parameters and error codes.
- Discover document paths and URLs before retrieving complete content via the [platform-claude/get-page](get-page.md) API.
- Search language-specific SDK documentation alongside general developer guides by providing an SDK language parameter.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/platform-claude/search-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "extended thinking budget_tokens"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `kind` | string | No | Only guide pages, API methods or API resources. |
| `limit` | number | No | Maximum results (default 10). |
| `query` | string | Yes | Keywords or phrase, e.g. `extended thinking budget_tokens`. |
| `sdk_language` | string | No | Search this SDK's API reference with the guides, e.g. `python`, `typescript`; default is the HTTP reference. Pattern: ^[A-Za-z#+-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "kind": null,
  "limit": 10,
  "observed_at_ms": 1798475155659,
  "query": "extended thinking budget_tokens",
  "results": [
    {
      "breadcrumb": [
        "Messages"
      ],
      "description": "A deprecated setting for earlier models. Set a fixed thinking budget with budget_tokens where adaptive thinking isn't available.",
      "endpoint": null,
      "kind": "prose_page",
      "path": "build-with-claude/extended-thinking",
      "rank": 1,
      "snippet": "Extended thinking is a special case of thinking for earlier models, where you set a token budget on each request. Claude thinks against that budget before it...",
      "title": "Extended thinking",
      "url": "https://platform.claude.com/docs/en/build-with-claude/extended-thinking"
    }
  ],
  "sdk_language": null,
  "source_url": "https://platform.claude.com/docs/mcp"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of results returned in the response. |
| `limit` | The maximum number of search results requested. |
| `query` | The search query string used to generate the results. |
| `results[].rank` | The 1-based relevance position of the result item. |
| `results[].title` | The display title of the matched documentation page. |
| `results[].path` | The relative URL path of the page on the documentation site. |
| `results[].url` | The full HTTPS URL linking to the documentation page. |
| `results[].kind` | The classification of the document, such as a guide page or API method. |
| `results[].breadcrumb[]` | An ordered list of navigation labels showing the page hierarchy. |
| `results[].snippet` | A short excerpt from the page showing the search terms in context. |

### Notes

- Defaults to returning up to 10 results if the limit parameter is omitted.
- The sdk_language parameter accepts language identifiers matching the pattern ^[A-Za-z#+-]+$ to search SDK-specific references instead of the default HTTP reference.
- Does not index Claude Code or Agent SDK documentation (such as hooks and sessions), which are published separately on code.claude.com.
- To read the full text of a discovered result, pass the value from results[].path to [platform-claude/get-page](get-page.md).
- Data comes from Claude Developer Platform docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/platform-claude/search-docs.json`](../../../catalog/models/platform-claude/search-docs.json) · Store page: https://www.sandbase.ai/model/platform-claude/search-docs
