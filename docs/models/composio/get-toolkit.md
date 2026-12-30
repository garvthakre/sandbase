# Composio Tool & Integration Directory Get Toolkit API: pricing, parameters and code examples

`composio/get-toolkit` · data API · Composio Tool & Integration Directory · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/composio-tool-integration-directory.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=composio%2Fget-toolkit#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Inspecting a specific Composio integration's authentication options, available tool/trigger counts, and setup documentation.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=composio%2Fget-toolkit#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=composio%2Fget-toolkit#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "composio/get-toolkit", "slug": "slack"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('composio/get-toolkit', {'slug': 'slack'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("composio/get-toolkit", {
  "slug": "slack"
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
	result, err := c.Run(ctx, "composio/get-toolkit", sandbase.Params{
		"slug": "slack",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/composio/get-toolkit` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Toolkit URL (for example, 'https://docs.composio.dev/toolkits/slack').  |
| `slug` | string |  | Toolkit slug (for example, 'slack', 'github', or 'gmail').  |
| `max_chars` | number |  | Maximum Markdown characters to return (default 24000).  |

## Details

This API retrieves detailed metadata and Markdown documentation for a specific Composio integration toolkit. It returns authentication requirements, tool and trigger counts, category classification, and reference text. Requests require either a toolkit slug or a toolkit documentation URL.

### Use cases

- Check authentication schemes and managed OAuth support before configuring an integration.
- Verify the total number of actions and event triggers available for a third-party service.
- Fetch Markdown setup instructions and integration FAQs to display inside developer tooling.
- Track the current deployed version and category for a specific toolkit.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/composio/get-toolkit" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "slack"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Maximum Markdown characters to return (default 24000). |
| `slug` | string | No | Toolkit slug (for example, 'slack', 'github', or 'gmail'). |
| `url` | string | No | Toolkit URL (for example, 'https://docs.composio.dev/toolkits/slack'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "auth": "OAUTH2",
  "category": "team chat",
  "content": "# Slack\n\nSlack is a channel-based messaging platform. With Slack, people can work together more effectively, connect all their software tools and services, a...",
  "description": "Slack is a channel-based messaging platform. With Slack, people can work together more effectively, connect all their software tools and services, and find t...",
  "headings": [
    "Slack"
  ],
  "managed_oauth": true,
  "markdown_url": "https://docs.composio.dev/toolkits/slack.md",
  "name": "Slack",
  "slug": "slack",
  "tools_count": 176,
  "triggers_count": 9,
  "truncated": true,
  "url": "https://docs.composio.dev/toolkits/slack",
  "version": "20261211_01"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `auth` | Authentication type required by the integration, such as 'OAUTH2'. |
| `category` | Functional category assigned to the toolkit (for example, 'team chat'). |
| `content` | Markdown-formatted documentation and setup instructions for the toolkit. |
| `headings[]` | Section headings extracted from the toolkit's documentation page. |
| `managed_oauth` | Boolean indicating whether Composio supports managed OAuth flows for this service. |
| `tools_count` | Total count of individual action tools provided by the toolkit. |
| `triggers_count` | Total count of event triggers supported by the toolkit. |
| `truncated` | Boolean indicating whether the markdown in 'content' was cut short by the character limit. |
| `version` | Version tag representing the current metadata release for the toolkit. |

### Notes

- Specify the target toolkit using either 'slug' (for example, 'slack') or 'url'.
- The 'content' field defaults to a maximum of 24,000 characters unless modified by 'max_chars'; when limited, 'truncated' is set to true.
- To discover available slugs and integration names across the directory, use [composio/search-toolkits](search-toolkits.md).
- Data comes from Composio Tool & Integration Directory and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/composio/get-toolkit.json`](../../../catalog/models/composio/get-toolkit.json) · Store page: https://www.sandbase.ai/model/composio/get-toolkit
