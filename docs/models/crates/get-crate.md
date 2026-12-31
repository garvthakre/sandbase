# crates.io Crate Details API: pricing, parameters and code examples

`crates/get-crate` · data API · crates.io · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/crates-io.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=crates%2Fget-crate#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look a crate up by name or pasted crates.io URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=crates%2Fget-crate#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=crates%2Fget-crate#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "crates/get-crate", "name": "syn"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('crates/get-crate', {'name': 'syn'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("crates/get-crate", {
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
	result, err := c.Run(ctx, "crates/get-crate", sandbase.Params{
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

Same call via the path form: `POST /v1/api/crates/get-crate` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted `https://crates.io/crates/{name}` URL (optionally `/{version}`); alternative to `name`.  |
| `name` | string |  | Crate name exactly as published on crates.io (case-sensitive; `-` and `_` are distinct). Alternative to `url`. Pattern: ^[A-Za-z0-9_-]+$.  |

## Details

Returns comprehensive metadata for a single Rust crate on crates.io, including download counts, repository links, categories, keywords, and full details for its default version. Requests require either the exact crate name or a direct crates.io crate URL. Details for non-default versions or full version histories are not included in this endpoint.

### Use cases

- Verify license terms, minimum supported Rust version (MSRV), and repository links before adding a dependency.
- Display package overviews and documentation links within developer portals or internal package registries.
- Track lifetime and recent download counts to evaluate the adoption and maintenance activity of a crate.
- Inspect default feature flags and enabled sub-features to configure Cargo dependency declarations correctly.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/crates/get-crate" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "syn"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `name` | string | No | Crate name exactly as published on crates.io (case-sensitive; `-` and `_` are distinct). Alternative to `url`. Pattern: ^[A-Za-z0-9_-]+$. |
| `url` | string | No | A pasted `https://crates.io/crates/{name}` URL (optionally `/{version}`); alternative to `name`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "crates_count": 1996,
      "created_at": "2017-02-10T01:52:09.447906Z",
      "description": "Crates to help you write procedural macros in Rust.",
      "name": "Procedural macro helpers",
      "slug": "development-tools::procedural-macro-helpers"
    }
  ],
  "crate_url": "https://crates.io/crates/syn",
  "created_at": "2016-09-07T15:22:40.491981Z",
  "default_version": "3.0.12",
  "description": "Parser for Rust source code",
  "documentation": "https://docs.rs/syn",
  "downloads": 3733447872,
  "homepage": null,
  "keywords": [
    {
      "crates_count": 1557,
      "created_at": "2014-11-21T08:29:54.511482Z",
      "keyword": "macros"
    }
  ],
  "name": "syn",
  "num_versions": 365,
  "observed_at_ms": 1798477962684,
  "recent_downloads": 1220700878,
  "repository": "https://github.com/dtolnay/syn",
  "source_url": "https://crates.io/api/v1/crates/syn?include=keywords%2Ccategories%2Cdownloads%2Cdefault_version",
  "trustpub_only": false,
  "updated_at": "2026-12-28T01:22:05.538805Z",
  "version": {
    "bin_names": [],
    "checksum": "b72eeaa69e2cd64084ba427a92c2838858189ee7942021345e2e5cedf20f3ae5",
    "crate": "syn",
    "crate_size": 314569,
    "created_at": "2026-12-28T01:22:05.538805Z",
    "description": "Parser for Rust source code",
    "documentation": "https://docs.rs/syn",
    "download_url": "https://crates.io/api/v1/crates/syn/3.0.12/download",
    "downloads": 470773,
    "edition": "2021",
    "features": [
      {
        "enables": [],
        "name": "clone-impls"
      }
    ],
    "has_lib": true,
    "homepage": null,
    "id": 4417367,
    "license": "MIT OR Apache-2.0",
    "lines_of_code": {
      "code": 43988,
      "comments": 440
    },
    "num": "3.0.12",
    "published_by": {
      "avatar": "https://avatars.githubusercontent.com/u/1940490?v=4",
      "id": 3618,
      "login": "dtolnay",
      "name": "David Tolnay",
      "url": "https://github.com/dtolnay"
    },
    "repository": "https://github.com/dtolnay/syn",
    "rust_version": "1.71",
    "trusted_publishing": false,
    "updated_at": "2026-12-28T01:22:05.538805Z",
    "version_url": "https://crates.io/crates/syn/3.0.12",
    "yank_message": null,
    "yanked": false
  },
  "yanked": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The exact, case-sensitive identifier of the crate on crates.io. |
| `downloads` | Total cumulative count of crate downloads across all released versions. |
| `recent_downloads` | Total count of crate downloads tracked over the most recent 90-day window. |
| `categories[].slug` | The categorical slug used on crates.io, with subcategories delimited by double colons. |
| `keywords[].keyword` | Tag assigned to the crate in its Cargo manifest for search discovery. |
| `default_version` | Semantic version string of the latest stable or non-yanked release. |
| `version.license` | SPDX license expression declared for the default release. |
| `version.rust_version` | Minimum supported Rust version required to compile the default release. |
| `version.checksum` | SHA-256 hash string of the packaged .crate file for the default version. |
| `version.features[].name` | Name of an optional feature flag available in the default version. |

### Notes

- You must provide either `name` or `url`; crate names are case-sensitive and treat hyphens (`-`) and underscores (`_`) as distinct characters.
- To view historical releases or yanked versions not marked as default, use [crates/list-versions](list-versions.md).
- To retrieve dependency trees or metadata for a specific release other than the default, call [crates/get-version](get-version.md).
- Data comes from crates.io and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/crates/get-crate.json`](../../../catalog/models/crates/get-crate.json) · Store page: https://www.sandbase.ai/model/crates/get-crate
