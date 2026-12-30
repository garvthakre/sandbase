# eCFR (Code of Federal Regulations) Structure API: pricing, parameters and code examples

`ecfr/structure` · data API · eCFR (Code of Federal Regulations) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ecfr-code-of-federal-regulations.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ecfr%2Fstructure#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To enumerate the sections of a part or the parts of a title before calling section or versions.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ecfr%2Fstructure#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ecfr%2Fstructure#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ecfr/structure", "title": "2"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ecfr/structure', {'title': '2'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ecfr/structure", {
  "title": "2"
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
	result, err := c.Run(ctx, "ecfr/structure", sandbase.Params{
		"title": "2",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ecfr/structure` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | 'current' or YYYY-MM-DD (point in time, not after the title's latest_issue_date from titles). Pattern: ^(current\|[0-9]{4}-[0-9]{2}-[0-9]{2})$.  |
| `part` | string |  | Return only this part's subtree (the part node becomes the root, depth 0). Pattern: ^[0-9A-Za-z][0-9A-Za-z._\-]*$.  |
| `title` | string | yes | CFR title number, 1-50, as a string ('14'). Pattern: ^[1-9][0-9]?$.  |
| `max_depth` | number |  | Deepest level to return relative to the root (0 = root only, 1 = root and its direct children).  |

## Details

The eCFR Structure API returns the hierarchical table of contents for a specified Code of Federal Regulations title on a given date, flattened in document order. It provides node-level metadata including labels, hierarchy paths, content sizes, and structural depths. The endpoint requires a title number and accepts optional filters for point-in-time dates, specific parts, and maximum depth.

### Use cases

- Enumerate all sections within a specific CFR part before requesting their full content.
- Build navigation trees or tables of contents for a federal regulation title.
- Inspect the structure of a regulatory title at a specific historical point in time.
- Discover the child parts or chapters within a title using depth-limited pruning.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ecfr/structure" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"title": "2"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | 'current' or YYYY-MM-DD (point in time, not after the title's latest_issue_date from titles). Pattern: ^(current/[0-9]{4}-[0-9]{2}-[0-9]{2})$. |
| `max_depth` | number | No | Deepest level to return relative to the root (0 = root only, 1 = root and its direct children). |
| `part` | string | No | Return only this part's subtree (the part node becomes the root, depth 0). Pattern: ^[0-9A-Za-z][0-9A-Za-z._\-]*$. |
| `title` | string | Yes | CFR title number, 1-50, as a string ('14'). Pattern: ^[1-9][0-9]?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 2320,
  "date": "current",
  "max_depth": null,
  "nodes": [
    {
      "child_count": 2,
      "depth": 0,
      "descendant_range": null,
      "generated_identifier": false,
      "hierarchy": {
        "appendix": null,
        "chapter": null,
        "part": null,
        "section": null,
        "subchapter": null,
        "subject_group": null,
        "subpart": null,
        "subtitle": null,
        "title": "2"
      },
      "identifier": "2",
      "label": "Title 2—Federal Financial Assistance",
      "label_description": "Federal Financial Assistance",
      "label_level": "Title 2",
      "received_on": null,
      "reserved": false,
      "size": 3015331,
      "type": "title",
      "url": "https://www.ecfr.gov/current/title-2",
      "volumes": null
    }
  ],
  "observed_at_ms": 1798436880914,
  "part": null,
  "source_url": "https://www.ecfr.gov/api/versioner/v1/structure/current/title-2.json",
  "title": 2,
  "truncated": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of structural nodes returned in the response array. |
| `nodes[].depth` | Zero-based depth level of the node relative to the root of the returned tree. |
| `nodes[].type` | Structural node type, such as 'title', 'subtitle', 'chapter', or 'part'. |
| `nodes[].identifier` | The alphanumeric identifier assigned to this structural level, such as the title number or part number. |
| `nodes[].label` | Full display label combining the node level designation and descriptive name. |
| `nodes[].size` | Byte size of the XML content associated with this node and its descendants. |
| `nodes[].hierarchy` | Object mapping parent structural levels, such as title, chapter, or part, to their respective identifiers. |
| `nodes[].reserved` | Boolean flag indicating whether the regulatory node is reserved for future use. |
| `truncated` | Boolean flag indicating whether the returned node tree was truncated. |

### Notes

- Requesting a full title without pruning via 'part' or 'max_depth' can return thousands of nodes and responses spanning multiple megabytes.
- The 'date' parameter accepts 'current' or a YYYY-MM-DD date string that cannot exceed the latest issue date obtained from [ecfr/titles](titles.md).
- Once specific section identifiers are found, retrieve section text using [ecfr/section](section.md) or inspect revision history with [ecfr/versions](versions.md).
- Data comes from eCFR (Code of Federal Regulations) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ecfr/structure.json`](../../../catalog/models/ecfr/structure.json) · Store page: https://www.sandbase.ai/model/ecfr/structure
