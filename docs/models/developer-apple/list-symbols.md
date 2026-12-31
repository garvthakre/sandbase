# Apple Developer Documentation Symbol Directory API: pricing, parameters and code examples

`developer-apple/list-symbols` · data API · Apple Developer Documentation · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/apple-developer-documentation.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=developer-apple%2Flist-symbols#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Enumerate the API surface of a framework (all types, methods and properties with their paths), or list every entitlement key under `bundleresources`, before reading pages with `get_documentation`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=developer-apple%2Flist-symbols#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=developer-apple%2Flist-symbols#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "developer-apple/list-symbols", "module": "familycontrols"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('developer-apple/list-symbols', {'module': 'familycontrols'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("developer-apple/list-symbols", {
  "module": "familycontrols"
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
	result, err := c.Run(ctx, "developer-apple/list-symbols", sandbase.Params{
		"module": "familycontrols",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/developer-apple/list-symbols` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Symbols per page.  |
| `cursor` | string |  | `next_cursor` from the previous page; omit for the first page.  |
| `module` | string | yes | First segment of a documentation path, e.g. `familycontrols`, `managedsettings`, `bundleresources`, `technologies`. Case-insensitive. Pattern: ^[A-Za-z0-9._-]+$.  |
| `language` | string |  | Interface language tree. `occ` (Objective-C) exists only for frameworks that expose it; otherwise `not_found` with the available languages named.  |

## Details

This API returns the complete symbol index of an Apple developer documentation module in sidebar hierarchy order. It requires a target module identifier and supports optional language selection and cursor-based pagination.

### Use cases

- Enumerate all types, methods, and properties of an Apple framework before fetching full page contents.
- List all available entitlement and Info.plist configuration keys under the bundleresources module.
- Audit a framework to identify all symbols flagged as beta or deprecated.
- Construct custom navigation sidebars or symbol search indexes for Swift or Objective-C documentation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/developer-apple/list-symbols" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"module": "familycontrols"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | `next_cursor` from the previous page; omit for the first page. |
| `language` | string | No | Interface language tree. `occ` (Objective-C) exists only for frameworks that expose it; otherwise `not_found` with the available languages named. |
| `limit` | number | No | Symbols per page. |
| `module` | string | Yes | First segment of a documentation path, e.g. `familycontrols`, `managedsettings`, `bundleresources`, `technologies`. Case-insensitive. Pattern: ^[A-Za-z0-9._-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "available_languages": [
    "swift"
  ],
  "language": "swift",
  "module": "familycontrols",
  "next_cursor": null,
  "observed_at_ms": 1798437194091,
  "offset": 0,
  "root": {
    "path": "familycontrols",
    "title": "Family Controls",
    "url": "https://developer.apple.com/documentation/familycontrols"
  },
  "source_url": "https://developer.apple.com/tutorials/data/index/familycontrols",
  "symbols": [
    {
      "beta": false,
      "deprecated": false,
      "depth": 0,
      "external": false,
      "group": null,
      "parent_path": null,
      "path": "familycontrols",
      "title": "Family Controls",
      "type": "module",
      "url": "https://developer.apple.com/documentation/familycontrols"
    }
  ],
  "total": 56
}
```

### Response fields

| Field | Meaning |
|---|---|
| `module` | The documentation module identifier that was queried. |
| `available_languages[]` | List of programming language interfaces supported by the module, such as swift or occ. |
| `symbols[].path` | Relative documentation path for the symbol, usable in subsequent documentation lookups. |
| `symbols[].type` | The kind of documentation node, such as module, class, struct, property, or method. |
| `symbols[].depth` | Zero-based integer representing the symbol's nesting depth in the documentation tree. |
| `symbols[].group` | The section header title that groups this symbol in the sidebar, or null if not grouped. |
| `symbols[].deprecated` | Boolean flag indicating whether the symbol is marked as deprecated by Apple. |
| `next_cursor` | Opaque pagination token for retrieving the next page of symbols, or null when on the last page. |
| `total` | Total number of symbols available in the module index. |

### Notes

- The module parameter is case-insensitive and accepts framework identifiers like familycontrols as well as collections like bundleresources.
- If an unsupported language code such as occ is requested for a Swift-only framework, the request returns a not_found response that lists the available languages.
- Results are windowed using limit and cursor; pass next_cursor into cursor to fetch subsequent pages.
- Individual symbol paths from symbols[].path can be fetched in full using [developer-apple/get-documentation](get-documentation.md).
- Data comes from Apple Developer Documentation and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/developer-apple/list-symbols.json`](../../../catalog/models/developer-apple/list-symbols.json) · Store page: https://www.sandbase.ai/model/developer-apple/list-symbols
