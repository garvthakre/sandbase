# Slack Developer Documentation Keyword Search API: pricing, parameters and code examples

`slack/search-docs` · data API · Slack Developer Documentation · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/slack-developer-documentation.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=slack%2Fsearch-docs#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

To find Slack Web API method docs, Events API specs, Bolt SDK guides, Block Kit docs, or changelog pages by keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=slack%2Fsearch-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=slack%2Fsearch-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "slack/search-docs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('slack/search-docs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("slack/search-docs", {});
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
	result, err := c.Run(ctx, "slack/search-docs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/slack/search-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `query` | string |  | Optional case-insensitive substring matched against documentation paths (e.g. 'chat.postMessage', 'bolt-python').  |
| `section` | string |  | Optional section filter (e.g. 'methods', 'events', 'tools', 'ai', 'block-kit', 'changelog').  |

## Details

This API searches and filters the Slack Developer Documentation index. It accepts an optional substring query, a section filter, and a result limit. It returns matching documentation entries along with their category, web URL, and direct Markdown URL.

### Use cases

- Locate the documentation and Markdown source for a specific Web API method like chat.postMessage.
- List all available developer documentation pages within a specific category such as block-kit or events.
- Find SDK setup guides and reference material for tools like Bolt for Python or JavaScript.
- Retrieve raw Markdown documentation links to feed relevant Slack API specs into an LLM context window.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/slack/search-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `query` | string | No | Optional case-insensitive substring matched against documentation paths (e.g. 'chat.postMessage', 'bolt-python'). |
| `section` | string | No | Optional section filter (e.g. 'methods', 'events', 'tools', 'ai', 'block-kit', 'changelog'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "items": [
    {
      "md_url": "https://docs.slack.dev/admins.md",
      "path": "/admins",
      "section": "admins",
      "url": "https://docs.slack.dev/admins"
    }
  ],
  "total_matched": 3604
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of documentation records returned in the current response. |
| `total_matched` | The total number of documentation records matching the search or filter criteria across the entire index. |
| `items` | Array containing matching documentation records. |
| `items[].path` | Relative URL path of the documentation page. |
| `items[].section` | Top-level documentation section or category the document belongs to. |
| `items[].url` | Full HTTPS URL to view the documentation page in a browser. |
| `items[].md_url` | Full HTTPS URL to access the raw Markdown source of the documentation page. |

### Notes

- The `query` parameter performs a case-insensitive substring match across document paths.
- Use the `section` parameter to restrict results to top-level sections such as `methods`, `events`, `tools`, `ai`, `block-kit`, or `changelog`.
- Once you locate a documentation path, you can fetch its full content using [slack/get-doc](get-doc.md).
- Data comes from Slack Developer Documentation and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/slack/search-docs.json`](../../../catalog/models/slack/search-docs.json) · Store page: https://www.sandbase.ai/model/slack/search-docs
