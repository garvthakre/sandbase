# Higgsfield API Docs Search Docs API: pricing, parameters and code examples

`docs-higgsfield/search-docs` · data API · Higgsfield API Docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/higgsfield-api-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=docs-higgsfield%2Fsearch-docs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find which Higgsfield API docs page or model workflow covers a topic (authentication, polling, webhooks, uploads, rate limits, a model's parameters).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=docs-higgsfield%2Fsearch-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=docs-higgsfield%2Fsearch-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "docs-higgsfield/search-docs", "query": "webhook delivery retries"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('docs-higgsfield/search-docs', {'query': 'webhook delivery retries'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("docs-higgsfield/search-docs", {
  "query": "webhook delivery retries"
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
	result, err := c.Run(ctx, "docs-higgsfield/search-docs", sandbase.Params{
		"query": "webhook delivery retries",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/docs-higgsfield/search-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum hits, 1-10 (the server returns at most 10). Defaults to 10.  |
| `query` | string | yes | Search text, e.g. webhook delivery retries.  |
| `max_snippet_chars` | number |  | Cut each snippet to this many characters. Defaults to 1500.  |

## Details

This API performs semantic searches across the Higgsfield API documentation and returns ranked matches with content snippets and anchor links. It requires a text query string, with optional parameters to limit total results and control the maximum character length of returned snippets. The output includes page paths and section anchors that can be used to retrieve complete documentation pages.

### Use cases

- Find documentation pages explaining authentication, rate limits, or webhook retry behavior.
- Look up model-specific parameter definitions and schema requirements by keyword.
- Locate the exact section anchor and file path needed to fetch a full page via [docs-higgsfield/get-page](get-page.md).
- Display contextual documentation snippets in internal developer tools based on natural language queries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/docs-higgsfield/search-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "webhook delivery retries"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum hits, 1-10 (the server returns at most 10). Defaults to 10. |
| `max_snippet_chars` | number | No | Cut each snippet to this many characters. Defaults to 1500. |
| `query` | string | Yes | Search text, e.g. webhook delivery retries. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "observed_at_ms": 1798475331906,
  "query": "webhook delivery retries",
  "results": [
    {
      "anchor": "delivery-and-retries",
      "markdown_url": "https://docs.higgsfield.ai/docs/how-to/webhooks.md",
      "path": "how-to/webhooks",
      "rank": 1,
      "snippet": "## Delivery and retries\n\n* Return any `2xx` response after durably recording the event.\n* Network failures and `5xx` responses are retried for up to two hour...",
      "snippet_chars": 736,
      "snippet_truncated": false,
      "title": "Delivery and retries",
      "url": "https://docs.higgsfield.ai/docs/how-to/webhooks#delivery-and-retries"
    }
  ],
  "source_url": "https://docs.higgsfield.ai/docs/mcp"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of search result items returned in this response. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the search was executed. |
| `query` | The exact search text string that was processed. |
| `results` | List of ranked documentation hits matching the search query. |
| `results[].rank` | The 1-based numerical position of the result ordered by relevance. |
| `results[].title` | The section or page heading title of the matching content. |
| `results[].path` | The relative documentation path that can be passed to [docs-higgsfield/get-page](get-page.md). |
| `results[].anchor` | The URL fragment identifier for the specific heading within the documentation page. |
| `results[].snippet` | Markdown text excerpt extracted from the matching documentation section. |
| `results[].snippet_truncated` | Boolean indicating whether the markdown snippet was cut off due to the maximum character limit. |

### Notes

- The `limit` parameter accepts integers from 1 to 10 and defaults to 10.
- The `max_snippet_chars` parameter defaults to 1500 characters to constrain snippet length.
- The search uses semantic matching, which means non-standard phrasing may return loosely correlated documentation sections.
- Use the `path` and `anchor` values from results as inputs to [docs-higgsfield/get-page](get-page.md) to read the full section text.
- Data comes from Higgsfield API Docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/docs-higgsfield/search-docs.json`](../../../catalog/models/docs-higgsfield/search-docs.json) · Store page: https://www.sandbase.ai/model/docs-higgsfield/search-docs
