# Hermes Agent Docs Plugins API: pricing, parameters and code examples

`nousresearch/plugins` · data API · Hermes Agent Docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hermes-agent-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nousresearch%2Fplugins#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find a Hermes plugin for a job (memory provider, web search, voice, desktop theme), check who maintains it and how to install it, or answer a pasted Plugin Catalogue URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nousresearch%2Fplugins#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nousresearch%2Fplugins#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nousresearch/plugins"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nousresearch/plugins', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nousresearch/plugins", {});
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
	result, err := c.Run(ctx, "nousresearch/plugins", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nousresearch/plugins` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Text to match in name, description or provided tool names.  |
| `url` | string |  | A Plugin Catalogue URL: /docs/plugins, /docs/plugins/{name} or /docs/plugins/by/{maintainer}. Pattern: ^https?://.  |
| `name` | string |  | Exact plugin name (case-insensitive), e.g. `brave-search`.  |
| `tier` | string |  | Tier.  |
| `limit` | number |  | Plugins per call, 1-100. Defaults to 25.  |
| `offset` | number |  | Skip this many matching plugins (use `next_offset`).  |
| `category` | string |  | Category.  |
| `maintainer` | string |  | Maintainer slug or name, e.g. `nousresearch`.  |

## Details

This API returns plugin listings from the Hermes Agent Plugin Catalogue, including descriptions, maintainers, capabilities, and CLI install commands. Requests can be filtered by exact plugin name, search query, category, tier, maintainer, or a direct documentation URL. When called with an empty body, it returns a paginated list of all catalogued plugins.

### Use cases

- Look up the CLI installation command and required environment variables for a specific plugin.
- Filter the catalogue by category to find plugins for specific tasks like memory or desktop integration.
- Find all plugins maintained by a specific user or organization slug.
- Parse and retrieve metadata from a pasted plugin catalogue URL.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nousresearch/plugins" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Category. |
| `limit` | number | No | Plugins per call, 1-100. Defaults to 25. |
| `maintainer` | string | No | Maintainer slug or name, e.g. `nousresearch`. |
| `name` | string | No | Exact plugin name (case-insensitive), e.g. `brave-search`. |
| `offset` | number | No | Skip this many matching plugins (use `next_offset`). |
| `q` | string | No | Text to match in name, description or provided tool names. |
| `tier` | string | No | Tier. |
| `url` | string | No | A Plugin Catalogue URL: /docs/plugins, /docs/plugins/{name} or /docs/plugins/by/{maintainer}. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "catalog_total": 3477,
  "count": 25,
  "next_offset": 25,
  "observed_at_ms": 1798475093171,
  "plugins": [
    {
      "added_at": "2026-12-27T20:00:07-08:00",
      "category": "memory",
      "description": "Share project notes across Hermes and other coding agents. When selected, sends prompts, tool arguments and results, memory writes and final replies to a sep...",
      "docs_url": "https://github.com/thedotmack/claude-mem/blob/8d500d18af0f6e96147dcb7851cd90781c3e7ab8/hermes/claude-mem/README.md",
      "featured_rank": null,
      "install_command": "hermes plugins install claude-mem",
      "maintainer": "thedotmack",
      "maintainer_slug": "thedotmack",
      "name": "claude-mem",
      "page_url": "https://hermesagent.com/docs/plugins/claude-mem",
      "platforms": [],
      "provides_hooks": [
        "post_tool_call"
      ],
      "provides_tools": [],
      "readme_url": "https://raw.githubusercontent.com/thedotmack/claude-mem/8d500d18af0f6e96147dcb7851cd90781c3e7ab8/hermes/claude-mem/README.md",
      "repo": "https://github.com/thedotmack/claude-mem",
      "requires_env": [],
      "requires_hermes": ">=0.21",
      "sha": "8d500d18af0f6e96147dcb7851cd90781c3e7ab8",
      "stars": 124358,
      "subdir": "hermes/claude-mem",
      "tier": "community",
      "updated_at": "2026-12-27T20:00:07-08:00",
      "version": "1.0.1"
    }
  ],
  "query": {
    "category": null,
    "limit": 25,
    "maintainer": null,
    "name": null,
    "offset": 0,
    "q": null,
    "tier": null
  },
  "source_url": "https://hermes-agent.nousresearch.com/docs/api/plugins.json",
  "total_count": 3477
}
```

### Response fields

| Field | Meaning |
|---|---|
| `catalog_total` | Total count of plugins available across the entire catalogue. |
| `next_offset` | Offset index to pass in the next request to retrieve the following page of plugins. |
| `plugins[].name` | Unique plugin name used for identification and installation. |
| `plugins[].category` | Functional category classification for the plugin, such as memory or desktop. |
| `plugins[].install_command` | Complete shell command used to install the plugin into a Hermes Agent environment. |
| `plugins[].requires_hermes` | Semver constraint specifying the minimum Hermes Agent version required, or null if unconstrained. |
| `plugins[].provides_hooks[]` | Lifecycle hook events handled by the plugin, such as post_tool_call. |
| `plugins[].sha` | Pinned Git commit hash associated with the listed plugin version. |
| `plugins[].stars` | Total star count of the plugin's source code repository. |

### Notes

- Pagination is controlled using `limit` (between 1 and 100, defaulting to 25) and `offset`, with the next page index given by `next_offset`.
- The `name` filter performs a case-insensitive exact match; an unrecognized name returns a `not_found` status.
- You can pass a full catalogue URL (e.g., `https://hermes-agent.nousresearch.com/docs/plugins/{name}`) into the `url` parameter instead of manual query filters.
- For general documentation text search beyond the plugin catalogue, refer to [nousresearch/search-docs](search-docs.md).
- Data comes from Hermes Agent Docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nousresearch/plugins.json`](../../../catalog/models/nousresearch/plugins.json) · Store page: https://www.sandbase.ai/model/nousresearch/plugins
