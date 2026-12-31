# GovInfo Collection Hierarchy API: pricing, parameters and code examples

`govinfo/browse-collection` · data API · GovInfo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/govinfo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=govinfo%2Fbrowse-collection#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Walk the U.S.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=govinfo%2Fbrowse-collection#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=govinfo%2Fbrowse-collection#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "govinfo/browse-collection", "collection": "uscode"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('govinfo/browse-collection', {'collection': 'uscode'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("govinfo/browse-collection", {
  "collection": "uscode"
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
	result, err := c.Run(ctx, "govinfo/browse-collection", sandbase.Params{
		"collection": "uscode",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/govinfo/browse-collection` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `path` | string |  | `browse_path` of a node returned by the previous level, e.g. `2024/title18/partI`. Pattern: ^[A-Za-z0-9._-]+(/[A-Za-z0-9._-]+)*$.  |
| `collection` | string | yes | Lowercase collection code, e.g. `uscode`, `cfr`, `plaw`. Pattern: ^[a-z0-9]{2,20}$.  |

## Details

This API returns a single level of the hierarchical browse tree for a specified GovInfo collection. It requires a collection code, such as uscode, and accepts an optional path parameter to inspect sub-levels like titles, parts, chapters, and sections. Calling the endpoint without a path returns the root nodes of the collection, such as edition years.

### Use cases

- Navigate the structural hierarchy of the U.S. Code by year, title, chapter, and section without running a text search.
- Build an expandable folder-tree navigation interface for legal and regulatory documents.
- Discover package and granule identifiers for legal sections at the leaf level.
- Locate direct PDF and HTML publication URLs for specific statutory chapters or sections.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/govinfo/browse-collection" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"collection": "uscode"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `collection` | string | Yes | Lowercase collection code, e.g. `uscode`, `cfr`, `plaw`. Pattern: ^[a-z0-9]{2,20}$. |
| `path` | string | No | `browse_path` of a node returned by the previous level, e.g. `2024/title18/partI`. Pattern: ^[A-Za-z0-9._-]+(/[A-Za-z0-9._-]+)*$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "collection": "uscode",
  "count": 32,
  "nodes": [
    {
      "browse_path": "2025",
      "granule_id": null,
      "heading": null,
      "html_url": null,
      "leaf_from": null,
      "leaf_to": null,
      "leaf_type": null,
      "level": 0,
      "node_id": null,
      "node_type": "node",
      "package_id": null,
      "pdf_size": null,
      "pdf_url": null,
      "publish_date": null,
      "title": "2025"
    }
  ],
  "observed_at_ms": 1798441768547,
  "path": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `collection` | The lowercase code of the queried publication collection, such as uscode. |
| `count` | The number of child nodes returned at the current hierarchy level. |
| `path` | The browse path submitted in the request, or null when viewing root-level nodes. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the collection browse data was recorded. |
| `nodes[].browse_path` | The path string to supply in subsequent requests to retrieve this node's children. |
| `nodes[].node_type` | The node classification, indicating 'node' for navigable branches or 'leaf' for individual documents. |
| `nodes[].level` | The zero-indexed depth integer of the node within the collection tree. |
| `nodes[].title` | The label or identifier for the node, such as an edition year, title number, or heading. |
| `nodes[].package_id` | The unique publication package identifier, populated when the entry is a leaf document. |
| `nodes[].pdf_url` | The direct web link to download the document as a PDF, populated on leaf nodes. |

### Notes

- Omit the path parameter to retrieve root-level nodes (such as publication years), and pass browse_path values from returned nodes to traverse downward.
- Document-level metadata such as granule_id, package_id, html_url, and pdf_url are null on container nodes and populated on leaf documents.
- Submitting a path that does not correspond to an existing node in the tree returns a not_found response.
- Available collection codes can be found using [govinfo/collections](collections.md), and retrieved package identifiers can be queried for content via [govinfo/document-text](document-text.md).
- Data comes from GovInfo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/govinfo/browse-collection.json`](../../../catalog/models/govinfo/browse-collection.json) · Store page: https://www.sandbase.ai/model/govinfo/browse-collection
