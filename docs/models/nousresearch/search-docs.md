# Hermes Agent Docs Topic Search API: pricing, parameters and code examples

`nousresearch/search-docs` · data API · Hermes Agent Docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hermes-agent-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nousresearch%2Fsearch-docs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find which Hermes Agent docs page and section covers a topic (installation, configuration, providers, memory, skills, cron, messaging gateway, plugins, Nous Portal setup).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nousresearch%2Fsearch-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nousresearch%2Fsearch-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nousresearch/search-docs", "query": "memory providers honcho"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nousresearch/search-docs', {'query': 'memory providers honcho'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nousresearch/search-docs", {
  "query": "memory providers honcho"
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
	result, err := c.Run(ctx, "nousresearch/search-docs", sandbase.Params{
		"query": "memory providers honcho",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nousresearch/search-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum hits, 1-20. Defaults to 10.  |
| `query` | string | yes | Search text, e.g. `memory providers honcho`.  |
| `language` | string |  | Docs language. Defaults to `en`.  |

## Details

This API searches the Hermes Agent documentation index and returns ranked section and paragraph hits matching a query. It requires a search query string and optionally accepts a document language and hit limit. Each result provides heading hierarchies, section anchors, relative file paths, and direct URLs.

### Use cases

- Locate documentation pages and sections for specific Hermes Agent capabilities, such as memory providers or plugins.
- Obtain page paths and section anchors to fetch full document text via the get-page API.
- Search documentation across supported languages including English and Simplified Chinese.
- Provide relevant documentation links inside an automated assistant or developer CLI.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nousresearch/search-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "memory providers honcho"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Docs language. Defaults to `en`. |
| `limit` | number | No | Maximum hits, 1-20. Defaults to 10. |
| `query` | string | Yes | Search text, e.g. `memory providers honcho`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "language": "en",
  "observed_at_ms": 1798475093508,
  "query": "memory providers honcho",
  "results": [
    {
      "anchor": "honcho",
      "content": null,
      "hierarchy": [
        "Memory Providers"
      ],
      "language": "en",
      "path": "user-guide/features/memory-providers",
      "rank": 1,
      "title": "Honcho",
      "type": "lvl3",
      "url": "https://hermesagent.com/docs/user-guide/features/memory-providers#honcho"
    }
  ],
  "source_url": "https://2jlbveyzn5-dsn.algolia.net/1/indexes/hermes%20docs/query",
  "total_hits": 31
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of search results returned in the current response. |
| `total_hits` | The total number of matches found across the documentation index. |
| `results[].rank` | The 1-based relevance rank of the result item. |
| `results[].title` | The title of the matched section or heading. |
| `results[].hierarchy` | An ordered list of heading titles indicating the document hierarchy above the match. |
| `results[].path` | The relative documentation path for the containing page. |
| `results[].anchor` | The URL fragment identifier pointing directly to the matched section. |
| `results[].url` | The full web URL pointing directly to the matched section anchor. |

### Notes

- The `limit` parameter accepts an integer between 1 and 20, defaulting to 10.
- The query engine includes typo tolerance and defaults to English (`en`).
- Pass `path` and `anchor` from any result into [nousresearch/get-page](get-page.md) as `path` and `section` to fetch the complete page or section text.
- Data comes from Hermes Agent Docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nousresearch/search-docs.json`](../../../catalog/models/nousresearch/search-docs.json) · Store page: https://www.sandbase.ai/model/nousresearch/search-docs
