# n8n Workflow Templates Details by ID API: pricing, parameters and code examples

`n8n/get-template` · data API · n8n Workflow Templates · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/n8n-workflow-templates.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=n8n%2Fget-template#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Inspecting a specific n8n workflow template after finding its ID via search_templates or a n8n.io/workflows/<id> URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=n8n%2Fget-template#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=n8n%2Fget-template#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "n8n/get-template", "id": 11807}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('n8n/get-template', {'id': 11807})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("n8n/get-template", {
  "id": 11807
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
	result, err := c.Run(ctx, "n8n/get-template", sandbase.Params{
		"id": 11807,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/n8n/get-template` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | number | yes | Numeric n8n workflow template ID (e.g. 11807).  |

## Details

This API returns the complete metadata for a specific n8n workflow template, including its author details, category tags, node list, and view metrics. It requires a single numeric workflow template ID as input.

### Use cases

- Inspect the list of required integration nodes before importing a workflow into an n8n instance.
- Display full template instructions and setup documentation within an internal automation portal.
- Verify the author's verification status and check template creation timestamps.
- Evaluate template popularity and usage trends using view metrics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/n8n/get-template" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": 11807}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | number | Yes | Numeric n8n workflow template ID (e.g. 11807). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "author_name": "Țugui Dragoș",
  "author_username": "tuguidragos",
  "author_verified": true,
  "categories": [
    "Support Chatbot"
  ],
  "created_at": "2025-12-15T00:09:52.569Z",
  "description": "## Quick overview\nAnswers customer questions on Email, Live Chat, WhatsApp, Slack and Discord from your own documentation, retrieved through a Supabase vecto...",
  "id": 11807,
  "name": "Answer multi-channel support queries with OpenAI RAG and Supabase",
  "node_count": 91,
  "nodes": [
    "Email Trigger (IMAP)"
  ],
  "recent_views": 5,
  "source_url": "https://api.n8n.io/api/templates/workflows/11807",
  "total_views": 10925,
  "url": "https://n8n.io/workflows/11807/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique numeric identifier of the workflow template. |
| `name` | Title of the workflow template. |
| `description` | Full description and setup instructions formatted in Markdown. |
| `categories[]` | Category tags applied to the template. |
| `author_username` | Platform username of the template creator. |
| `author_verified` | Boolean indicating whether the template author is verified. |
| `created_at` | Date and time the template was created, formatted as an ISO 8601 timestamp. |
| `node_count` | Total number of nodes configured inside the workflow. |
| `nodes[]` | Names of distinct n8n nodes and triggers included in the workflow. |
| `total_views` | Cumulative view count for the template on n8n.io. |

### Notes

- Template IDs can be discovered using [n8n/search-templates](search-templates.md) or extracted directly from n8n.io workflow URLs.
- The `nodes` array lists unique node types used in the workflow, whereas `node_count` reflects the sum of all node instances.
- The `description` field returns raw Markdown text that may require parsing before rendering in a web interface.
- Data comes from n8n Workflow Templates and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/n8n/get-template.json`](../../../catalog/models/n8n/get-template.json) · Store page: https://www.sandbase.ai/model/n8n/get-template
