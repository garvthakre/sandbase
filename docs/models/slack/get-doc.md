# Slack Developer Documentation Markdown Content API: pricing, parameters and code examples

`slack/get-doc` · data API · Slack Developer Documentation · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/slack-developer-documentation.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=slack%2Fget-doc#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Get Slack developer documentation in Markdown with parsed metadata and section headings using a Web API method, relative doc path, or full page URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=slack%2Fget-doc#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=slack%2Fget-doc#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "slack/get-doc", "method": "chat.postMessage"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('slack/get-doc', {'method': 'chat.postMessage'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("slack/get-doc", {
  "method": "chat.postMessage"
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
	result, err := c.Run(ctx, "slack/get-doc", sandbase.Params{
		"method": "chat.postMessage",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/slack/get-doc` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full docs.slack.dev page URL.  |
| `path` | string |  | Relative docs path (e.g. 'quickstart' or 'tools/bolt-js').  |
| `method` | string |  | Slack Web API method name (e.g. 'chat.postMessage').  |

## Details

This API retrieves developer documentation from docs.slack.dev in Markdown format with parsed metadata and section headings. It accepts either a Slack Web API method name, a relative documentation path, or a full documentation page URL.

### Use cases

- Retrieving endpoint specifications, arguments, and rate limits for a specific Slack Web API method.
- Ingesting clean Markdown documentation into coding assistants and context pipelines for bot development.
- Extracting section outlines and guide contents for Slack SDKs and Bolt frameworks.
- Fetching full page content for documentation links discovered via [slack/search-docs](search-docs.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/slack/get-doc" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"method": "chat.postMessage"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `method` | string | No | Slack Web API method name (e.g. 'chat.postMessage'). |
| `path` | string | No | Relative docs path (e.g. 'quickstart' or 'tools/bolt-js'). |
| `url` | string | No | Full docs.slack.dev page URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "doc_type": "reference",
  "headings": [
    "chat.postMessage method"
  ],
  "http_method": "POST",
  "markdown": "Source: https://docs.slack.dev/reference/methods/chat.postMessage\n\n> **Coding agents:** the Slack plugin's `slack-api` skill covers this topic. If the user y...",
  "md_url": "https://docs.slack.dev/reference/methods/chat.postMessage.md",
  "method_name": "chat.postMessage",
  "rate_limit": "t5",
  "summary": "Sends a message to a channel.",
  "title": "chat.postMessage API method",
  "url": "https://docs.slack.dev/reference/methods/chat.postMessage"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `doc_type` | Document classification type, such as 'reference'. |
| `headings[]` | List of major section heading titles found across the documentation page. |
| `http_method` | HTTP request method used to call the API endpoint, such as 'POST'. |
| `markdown` | Full page documentation content rendered in plain Markdown format. |
| `md_url` | Direct URL pointing to the raw Markdown file on docs.slack.dev. |
| `method_name` | Name of the Slack Web API method described on the page. |
| `rate_limit` | Slack API rate limit tier assigned to the endpoint (e.g., 't5'). |
| `summary` | Short summary explaining the purpose of the API method or guide. |
| `title` | Official page title extracted from the document frontmatter. |
| `url` | Canonical web address of the documentation page on docs.slack.dev. |

### Notes

- Requests accept either 'method' (e.g. 'chat.postMessage'), 'path' (e.g. 'quickstart' or 'tools/bolt-js'), or a full 'url'.
- Method-specific metadata such as 'http_method', 'method_name', and 'rate_limit' are present on API reference pages and may be absent or null on general guides.
- Use [slack/search-docs](search-docs.md) to discover relevant documentation paths or method names before fetching full pages.
- Data comes from Slack Developer Documentation and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/slack/get-doc.json`](../../../catalog/models/slack/get-doc.json) · Store page: https://www.sandbase.ai/model/slack/get-doc
