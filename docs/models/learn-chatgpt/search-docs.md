# ChatGPT and Codex Docs Topic Search API: pricing, parameters and code examples

`learn-chatgpt/search-docs` · data API · ChatGPT and Codex docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/chatgpt-and-codex-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=learn-chatgpt%2Fsearch-docs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find which ChatGPT or Codex page and section covers one topic (hooks, AGENTS.md, subagents, sandboxing, plugins, skills, scheduled tasks, browser, Sites, pricing) before reading it with get_page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=learn-chatgpt%2Fsearch-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=learn-chatgpt%2Fsearch-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "learn-chatgpt/search-docs", "q": "hooks"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('learn-chatgpt/search-docs', {'q': 'hooks'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("learn-chatgpt/search-docs", {
  "q": "hooks"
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
	result, err := c.Run(ctx, "learn-chatgpt/search-docs", sandbase.Params{
		"q": "hooks",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/learn-chatgpt/search-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string | yes | Search text for one topic, e.g. codex hooks or plugin capability boundaries. A query that combines topics (skills recurring tasks browser use, Business Hub brand visibility reports) returns tangential partial matches…  |
| `limit` | number |  | Results to return (default 10).  |
| `cursor` | string |  | next_cursor from an earlier result, to continue the same query. Pattern: ^[0-9]{1,6}\.[0-9]{1,3}\.[A-Za-z0-9+/=_-]{1,480}$.  |

## Details

This API searches official OpenAI documentation restricted to learn.chatgpt.com, covering guides, references, changelogs, and announcements for ChatGPT and Codex. It requires a search query string for a single topic and optionally accepts pagination parameters to retrieve matching page and section records.

### Use cases

- Locate the specific documentation page slug and section anchor for Codex hooks or CLI commands.
- Identify which guides cover agent configurations such as sandboxing, subagents, or AGENTS.md.
- Find documentation entries for ChatGPT features like plugins, skills, scheduled tasks, and browsing.
- Retrieve page slugs to fetch full document text through the get-page endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/learn-chatgpt/search-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"q": "hooks"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor from an earlier result, to continue the same query. Pattern: ^[0-9]{1,6}\.[0-9]{1,3}\.[A-Za-z0-9+/=_-]{1,480}$. |
| `limit` | number | No | Results to return (default 10). |
| `q` | string | Yes | Search text for one topic, e.g. codex hooks or plugin capability boundaries. A query that combines topics (skills recurring tasks browser use, Business Hub brand visibility reports) returns tangential partial matches (see match per result); search skills, scheduled tasks and browser separately. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "next_cursor": "11.10._",
  "observed_at_ms": 1798475168194,
  "query": {
    "cursor": null,
    "limit": 10,
    "q": "hooks"
  },
  "results": [
    {
      "anchor": null,
      "hierarchy": [
        "Hooks"
      ],
      "hit_type": "lvl1",
      "match": "full",
      "matched_words": [
        "hooks"
      ],
      "page_url": "https://learn.chatgpt.com/docs/hooks",
      "rank": 1,
      "section": null,
      "slug": "hooks",
      "snippet": null,
      "title": "Hooks",
      "url": "https://learn.chatgpt.com/docs/hooks"
    }
  ],
  "source_url": "https://developers.openai.com/mcp",
  "upstream_total_hits": 122
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of search results returned in the current response page. |
| `next_cursor` | Opaque pagination string to pass into the cursor parameter to fetch the next set of results, or null if no further pages exist. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the search request was processed. |
| `upstream_total_hits` | Total count of matching records found across the upstream documentation index. |
| `results[].slug` | Documentation page identifier that can be supplied directly to [learn-chatgpt/get-page](get-page.md). |
| `results[].title` | Title of the documentation page where the match was found. |
| `results[].section` | Heading text of the specific matched section, or null if the match is at the page root. |
| `results[].anchor` | HTML fragment identifier for the matching heading, or null if matched at the page root. |
| `results[].match` | Degree of match against query terms, returning 'full', 'partial', or 'none'. |
| `results[].matched_words` | Array of specific query words that appeared within the matched record. |

### Notes

- Queries should target one topic per call; combining multiple distinct topics causes the search to drop keywords and return tangential partial matches.
- Paginate through result sets by setting cursor to the next_cursor string from the prior response alongside the same q parameter.
- Use the returned results[].slug with [learn-chatgpt/get-page](get-page.md) to retrieve the complete content of a matching guide.
- Data comes from ChatGPT and Codex docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/learn-chatgpt/search-docs.json`](../../../catalog/models/learn-chatgpt/search-docs.json) · Store page: https://www.sandbase.ai/model/learn-chatgpt/search-docs
