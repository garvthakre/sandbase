# n8n Workflow Templates Search Templates API: pricing, parameters and code examples

`n8n/search-templates` · data API · n8n Workflow Templates · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/n8n-workflow-templates.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=n8n%2Fsearch-templates#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding n8n automation workflows, AI agent templates, RAG pipelines, or integration blueprints.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=n8n%2Fsearch-templates#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=n8n%2Fsearch-templates#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "n8n/search-templates"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('n8n/search-templates', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("n8n/search-templates", {});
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
	result, err := c.Run(ctx, "n8n/search-templates", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/n8n/search-templates` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1).  |
| `limit` | number |  | Number of templates per page (default 20, max 50).  |
| `query` | string |  | Optional search query (e.g. 'slack', 'rag', 'openai').  |
| `category` | string |  | Optional category name filter (e.g. 'AI', 'AI Chatbot', 'Marketing').  |
| `continuation` | string |  | Opaque page cursor from a previous response.  |

## Details

This API searches and retrieves n8n automation workflow templates based on keywords and categories. It accepts optional filter parameters including search text, category names, page limits, and pagination tokens. The response contains a list of matching templates with their metadata, used node types, author information, and view counts.

### Use cases

- Search for pre-built AI agent and RAG workflow templates using specific tool integrations.
- Filter workflow blueprints by category to discover automation patterns for marketing or customer support.
- Display community-created templates within an internal workflow builder interface.
- Monitor popular automation solutions by sorting and inspecting view metrics across templates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/n8n/search-templates" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Optional category name filter (e.g. 'AI', 'AI Chatbot', 'Marketing'). |
| `continuation` | string | No | Opaque page cursor from a previous response. |
| `limit` | number | No | Number of templates per page (default 20, max 50). |
| `page` | number | No | 1-based page number (default 1). |
| `query` | string | No | Optional search query (e.g. 'slack', 'rag', 'openai'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "2",
  "items": [
    {
      "author_name": "Țugui Dragoș",
      "author_username": "tuguidragos",
      "created_at": "2025-12-15T00:09:52.569Z",
      "description": "Quick overview\nAnswers customer questions on Email, Live Chat, WhatsApp, Slack and Discord from your own documentation, retrieved through a Supabase vector s...",
      "id": 11807,
      "name": "Answer multi-channel support queries with OpenAI RAG and Supabase",
      "nodes": [
        "Send Email"
      ],
      "price": 0,
      "purchase_url": null,
      "total_views": 2462,
      "url": "https://n8n.io/workflows/11807/"
    }
  ],
  "page": 1,
  "source_url": "https://api.n8n.io/api/templates/search?rows=20&page=1",
  "total_workflows": 14444
}
```

### Response fields

| Field | Meaning |
|---|---|
| `continuation` | An opaque string token used as a cursor to fetch the subsequent page of results. |
| `page` | The current 1-based page index of the returned results. |
| `total_workflows` | The total number of workflow templates matching the search criteria. |
| `items[].id` | The unique integer identifier for the workflow template. |
| `items[].name` | The display title of the workflow template. |
| `items[].description` | A text summary detailing what the workflow does and how it works. |
| `items[].author_name` | The full display name of the user who published the workflow template. |
| `items[].nodes[]` | A list of strings representing the names of the n8n integration nodes used within the workflow. |
| `items[].total_views` | The total view count recorded for the workflow template. |
| `items[].url` | The public web URL for viewing the workflow on n8n.io. |

### Notes

- Results can be paginated using either the 1-based `page` integer or the cursor string provided in `continuation`.
- The `limit` parameter defines the number of templates per page, defaulting to 20 with a maximum of 50.
- To discover valid category strings for the `category` filter, check [n8n/list-categories](list-categories.md).
- To retrieve the full workflow structure and node configurations for an item, pass its `id` to [n8n/get-template](get-template.md).
- Data comes from n8n Workflow Templates and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/n8n/search-templates.json`](../../../catalog/models/n8n/search-templates.json) · Store page: https://www.sandbase.ai/model/n8n/search-templates
