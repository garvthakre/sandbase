# crates.io List Reverse Dependencies API: pricing, parameters and code examples

`crates/list-reverse-dependencies` · data API · crates.io · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/crates-io.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=crates%2Flist-reverse-dependencies#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

See who uses a crate and how (optional, dev-only, pinned requirement).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=crates%2Flist-reverse-dependencies#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=crates%2Flist-reverse-dependencies#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "crates/list-reverse-dependencies", "name": "syn"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('crates/list-reverse-dependencies', {'name': 'syn'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("crates/list-reverse-dependencies", {
  "name": "syn"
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
	result, err := c.Run(ctx, "crates/list-reverse-dependencies", sandbase.Params{
		"name": "syn",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/crates/list-reverse-dependencies` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string | yes | Crate name exactly as published on crates.io (case-sensitive; `-` and `_` are distinct). Pattern: ^[A-Za-z0-9_-]+$.  |
| `cursor` | string |  | `next_cursor` from a previous page (the page number). Pattern: ^[0-9]+$.  |
| `per_page` | number |  | Per page.  |

## Details

This API retrieves a paginated list of crates that depend on a specified Rust crate, ordered by the dependent's total download count. It requires the target crate's exact name and accepts optional pagination settings for page number and page size. Each entry details the dependent version, dependency requirement, dependency kind, and enabled features.

### Use cases

- Analyze the downstream adoption and impact of an open-source Rust library.
- Check what version ranges downstream packages specify before releasing breaking changes.
- Audit whether dependents use a package as a normal, dev, or optional dependency.
- Identify which specific crate feature flags are most frequently enabled by dependents.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/crates/list-reverse-dependencies" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "syn"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | `next_cursor` from a previous page (the page number). Pattern: ^[0-9]+$. |
| `name` | string | Yes | Crate name exactly as published on crates.io (case-sensitive; `-` and `_` are distinct). Pattern: ^[A-Za-z0-9_-]+$. |
| `per_page` | number | No | Per page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "crate": "syn",
  "dependents": [
    {
      "crate": "thiserror-impl",
      "crate_url": "https://crates.io/crates/thiserror-impl",
      "default_features": true,
      "downloads": 2250203323,
      "features": [],
      "kind": "normal",
      "optional": false,
      "published_by": "dtolnay",
      "req": "^3",
      "target": null,
      "version": "2.0.27",
      "version_id": 4419794,
      "version_published_at": "2026-12-28T04:19:43.138316Z",
      "version_yanked": false
    }
  ],
  "observed_at_ms": 1798477969751,
  "page": 1,
  "per_page": 10,
  "source_url": "https://crates.io/api/v1/crates/syn/reverse_dependencies?page=1&per_page=10",
  "total": 20894
}
```

### Response fields

| Field | Meaning |
|---|---|
| `crate` | The name of the target crate whose reverse dependencies are being listed. |
| `dependents[].crate` | The name of the dependent crate that relies on the target crate. |
| `dependents[].downloads` | The total lifetime download count of the dependent crate. |
| `dependents[].kind` | The dependency type, such as 'normal', 'dev', or 'build'. |
| `dependents[].req` | The SemVer version requirement string specified by the dependent crate, such as '^3'. |
| `dependents[].features[]` | List of explicit crate features enabled by the dependent crate. |
| `dependents[].version` | The version string of the dependent crate that declares this dependency. |
| `dependents[].version_yanked` | A boolean indicating whether the dependent crate's version has been yanked. |
| `page` | The current page number of the paginated results. |
| `total` | The total number of reverse dependencies recorded for the crate. |

### Notes

- The crate `name` is case-sensitive and must match the exact published identifier, where hyphens and underscores are treated as distinct.
- Pagination uses page numbers; pass the next page integer into `cursor` or specify `per_page` to adjust the number of returned records.
- To inspect metadata or downloads for a specific dependent, use [crates/get-crate](get-crate.md) or [crates/get-version](get-version.md).
- Data comes from crates.io and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/crates/list-reverse-dependencies.json`](../../../catalog/models/crates/list-reverse-dependencies.json) · Store page: https://www.sandbase.ai/model/crates/list-reverse-dependencies
