# MCP Registry Hugging Face Spaces API: pricing, parameters and code examples

`mcp-registry/mcp-spaces` · data API · MCP Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mcp-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mcp-registry%2Fmcp-spaces#inspect)

**Price:** $0.026979 per run in this example (actual price may vary) · **Modes:** sync

List public Hugging Face Spaces related to Model Context Protocol (MCP) filtered by keyword and ordered by popularity, trending status, or modification date.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.026979 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.026979)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mcp-registry%2Fmcp-spaces#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mcp-registry%2Fmcp-spaces#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mcp-registry/mcp-spaces"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mcp-registry/mcp-spaces', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mcp-registry/mcp-spaces", {});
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
	result, err := c.Run(ctx, "mcp-registry/mcp-spaces", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mcp-registry/mcp-spaces` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Order of the Spaces: likes (default), trending or changed.  |
| `keyword` | string |  | Search word, such as “playwright” or “github”, up to 100 characters. In search it is matched against server names, titles and descriptions; in mcp_spaces it adds a topic. Required in search, optional elsewhere.  |

## Details

This endpoint returns up to 50 public Hugging Face Spaces related to MCP. Callers can supply an optional search keyword and choose whether to order records by likes, trending scores, or recent changes. Each entry includes author information, SDK environments, like tallies, tags, and repository links.

### Use cases

- Find popular Gradio applications configured for MCP server interactions.
- Track trending community-built MCP agents and hackathon entries.
- Filter Hugging Face Spaces by specific keywords such as playwright or github to discover specialized tools.
- Monitor recently modified MCP projects on the Hugging Face platform.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mcp-registry/mcp-spaces" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | No | Search word, such as “playwright” or “github”, up to 100 characters. In search it is matched against server names, titles and descriptions; in mcp_spaces it adds a topic. Required in search, optional elsewhere. |
| `sort` | string | No | Order of the Spaces: likes (default), trending or changed. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "mcp_spaces",
  "count": 50,
  "platform": "mcp_registry",
  "results": [
    {
      "attribution": "Public MCP Spaces metadata from Hugging Face Hub API (https://huggingface.co/api/spaces). Individual Spaces carry their own repository licenses.",
      "author": "Agents-MCP-Hackathon",
      "collected_at": "2026-12-27T14:53:42+00:00",
      "created_at": "2025-06-06T08:14:06+00:00",
      "license": "HF-Public-Catalog-API",
      "like_count": 205,
      "platform": "mcp_registry",
      "rank": 1,
      "sdk": "gradio",
      "source": "hf_spaces",
      "space_id": "Agents-MCP-Hackathon/Graphify",
      "tags": [
        "gradio"
      ],
      "url": "https://huggingface.co/spaces/Agents-MCP-Hackathon/Graphify"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of Spaces returned in the response batch. |
| `results[].space_id` | Identifier of the Space, formatted as author name slash project name. |
| `results[].author` | Account or organization name that maintains the Space. |
| `results[].like_count` | Total count of likes awarded to the Space on Hugging Face. |
| `results[].sdk` | Application framework powering the Space, such as gradio. |
| `results[].tags[]` | Topic labels and classification tags attached to the Space. |
| `results[].url` | Direct link to access the Space on Hugging Face. |
| `results[].created_at` | Timestamp marking when the Space was first registered. |

### Notes

- Responses return a maximum of 50 Spaces per request.
- The sort parameter accepts likes, trending, or changed, defaulting to likes.
- The keyword parameter accepts string queries up to 100 characters.

### Pricing

$0.026979 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mcp-registry/mcp-spaces.json`](../../../catalog/models/mcp-registry/mcp-spaces.json) · Store page: https://www.sandbase.ai/model/mcp-registry/mcp-spaces
