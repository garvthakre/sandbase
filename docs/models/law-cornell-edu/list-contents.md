# Cornell LII Code Table of Contents API: pricing, parameters and code examples

`law-cornell-edu/list-contents` · data API · Cornell LII · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cornell-lii.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=law-cornell-edu%2Flist-contents#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To navigate: list the sections of 25 U.S.C.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=law-cornell-edu%2Flist-contents#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=law-cornell-edu%2Flist-contents#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "law-cornell-edu/list-contents", "url": "https://www.law.cornell.edu/cfr/text"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('law-cornell-edu/list-contents', {'url': 'https://www.law.cornell.edu/cfr/text'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("law-cornell-edu/list-contents", {
  "url": "https://www.law.cornell.edu/cfr/text"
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
	result, err := c.Run(ctx, "law-cornell-edu/list-contents", sandbase.Params{
		"url": "https://www.law.cornell.edu/cfr/text",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/law-cornell-edu/list-contents` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | LII contents page URL under /uscode/text, /cfr/text or /regulations, e.g. https://www.law.cornell.edu/uscode/text/25/chapter-21.  |
| `limit` | number |  | Entries to return (default 200).  |
| `offset` | number |  | Entries to skip (default 0).  |

## Details

This API retrieves table-of-contents listings, breadcrumbs, and child elements for US Code, Code of Federal Regulations (CFR), and state regulation hierarchy pages on Cornell Legal Information Institute (LII). It requires an LII contents page URL under `/uscode/text`, `/cfr/text`, or `/regulations`, along with optional pagination parameters. The returned children can be deeper structural divisions or individual regulation and code sections.

### Use cases

- List all titles and top-level divisions available in the Code of Federal Regulations.
- Enumerate the parts or subparts of a specific US Code chapter to construct navigation trees.
- Discover individual section URLs within a state agency regulatory chapter.
- Traverse hierarchy links obtained from breadcrumb URLs returned by regulatory section endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/law-cornell-edu/list-contents" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.law.cornell.edu/cfr/text"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Entries to return (default 200). |
| `offset` | number | No | Entries to skip (default 0). |
| `url` | string | Yes | LII contents page URL under /uscode/text, /cfr/text or /regulations, e.g. https://www.law.cornell.edu/uscode/text/25/chapter-21. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "breadcrumbs": [
    {
      "name": "Electronic Code of Federal Regulations (e-CFR)",
      "url": null
    }
  ],
  "count": 49,
  "items": [
    {
      "group": null,
      "label": "Title 1 - General Provisions",
      "url": "https://www.law.cornell.edu/cfr/text/1"
    }
  ],
  "next_offset": null,
  "observed_at_ms": 1798437467475,
  "offset": 0,
  "page_title": "Electronic Code of Federal Regulations (e-CFR): Table Of Contents",
  "total": 49,
  "url": "https://www.law.cornell.edu/cfr/text"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `page_title` | The title string of the table of contents page. |
| `url` | The target LII URL requested for this table of contents page. |
| `breadcrumbs[].name` | The display name for a node in the hierarchical navigation breadcrumb path. |
| `breadcrumbs[].url` | The full URL for the breadcrumb level, or null if it is the current page. |
| `items[].label` | The text label describing the child division, title, part, or section. |
| `items[].url` | The absolute URL pointing to the child contents page or individual section. |
| `items[].group` | The subject group heading associated with the item, typically used in CFR listings, or null if unassigned. |
| `total` | The total number of child entries available under this contents page. |
| `offset` | The index offset indicating where the returned items slice begins. |
| `next_offset` | The offset integer to supply for fetching the next page of results, or null if no further items remain. |

### Notes

- Input URLs must correspond to an LII hierarchy page under `/uscode/text`, `/cfr/text`, or `/regulations`.
- Pagination uses `limit` (default 200, maximum 1000) and `offset` (default 0); `next_offset` provides the subsequent offset value.
- Child URLs pointing to terminal sections can be retrieved using [law-cornell-edu/get-cfr-section](get-cfr-section.md), [law-cornell-edu/get-us-code-section](get-us-code-section.md), or [law-cornell-edu/get-state-regulation](get-state-regulation.md).
- Data comes from Cornell LII and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/law-cornell-edu/list-contents.json`](../../../catalog/models/law-cornell-edu/list-contents.json) · Store page: https://www.sandbase.ai/model/law-cornell-edu/list-contents
