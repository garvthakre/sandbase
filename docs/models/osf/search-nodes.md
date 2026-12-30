# Open Science Framework Search Nodes API: pricing, parameters and code examples

`osf/search-nodes` · data API · Open Science Framework · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/open-science-framework.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=osf%2Fsearch-nodes#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

When searching OSF for public research projects, datasets, replication studies, or lab workspaces.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=osf%2Fsearch-nodes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=osf%2Fsearch-nodes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "osf/search-nodes"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('osf/search-nodes', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("osf/search-nodes", {});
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
	result, err := c.Run(ctx, "osf/search-nodes", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/osf/search-nodes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tag` | string |  | Optional tag filter (filter[tags]).  |
| `page` | number |  | 1-based page number (default 1).  |
| `query` | string |  | Optional title substring filter (filter[title]).  |
| `category` | string |  | Optional OSF node category (e.g. 'project', 'data', 'software', 'communication').  |
| `page_size` | number |  | Results per page (default 10).  |

## Details

This API searches public research projects, workspaces, and datasets hosted on the Open Science Framework. It accepts optional filter parameters such as title substrings, tags, and category types, along with page and page size values. The endpoint returns a paginated list of matching nodes with metadata and identifiers.

### Use cases

- Find public research projects and datasets related to a specific scientific keyword or title phrase.
- Discover lab workspaces and replication protocols classified under a specific node category.
- Identify shared research assets tagged with domain-specific terminology.
- Retrieve unique OSF project identifiers to inspect individual node details or files using downstream endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/osf/search-nodes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Optional OSF node category (e.g. 'project', 'data', 'software', 'communication'). |
| `page` | number | No | 1-based page number (default 1). |
| `page_size` | number | No | Results per page (default 10). |
| `query` | string | No | Optional title substring filter (filter[title]). |
| `tag` | string | No | Optional tag filter (filter[tags]). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": {
    "next_page": 2
  },
  "nodes": [
    {
      "category": "project",
      "date_created": "2026-06-12T14:24:34.622354",
      "date_modified": "2026-12-28T16:18:33.465698",
      "description": "In this study, we will use LLMs to annotate the expression of romantic and sexual love in the texts of the most popular movies (1977-2018) and songs (2073-20...",
      "fork": false,
      "id": "z5un3",
      "public": true,
      "registration": false,
      "tags": [],
      "title": "Dynamics of romantic love in the texts of popular movies and songs from 1973 to 2023",
      "url": "https://osf.io/z5un3/"
    }
  ],
  "page": 1,
  "page_size": 10,
  "total": 662948
}
```

### Response fields

| Field | Meaning |
|---|---|
| `continuation.next_page` | The 1-based page number for the next page of results, or absent if no subsequent pages exist. |
| `nodes[].id` | The unique OSF identifier for the node, used to query specific projects directly. |
| `nodes[].category` | The classification assigned to the node, such as 'project', 'data', or 'software'. |
| `nodes[].title` | The public title of the research project or workspace. |
| `nodes[].description` | The textual summary or abstract provided for the node. |
| `nodes[].date_created` | The timestamp when the node was created, formatted in ISO 8601 UTC format. |
| `nodes[].date_modified` | The timestamp when the node was last updated, formatted in ISO 8601 UTC format. |
| `nodes[].tags` | A list of keyword strings associated with the node by its contributors. |
| `nodes[].url` | The direct web URL to access the node on OSF. |
| `total` | The total count of public nodes matching the specified search criteria. |

### Notes

- Pagination uses 1-based indexing controlled by `page` and `page_size`, with default values of 1 and 10 respectively.
- Query filtering operates on title substrings via `query` and tag exact matches via `tag`.
- Once a node ID is retrieved, detailed metadata can be fetched via [osf/get-node](get-node.md) and its associated files can be browsed using [osf/list-node-files](list-node-files.md).
- Data comes from Open Science Framework and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/osf/search-nodes.json`](../../../catalog/models/osf/search-nodes.json) · Store page: https://www.sandbase.ai/model/osf/search-nodes
