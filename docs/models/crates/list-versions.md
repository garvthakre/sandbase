# crates.io Version History API: pricing, parameters and code examples

`crates/list-versions` · data API · crates.io · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/crates-io.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=crates%2Flist-versions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Enumerate a crate's version history or find the highest release of each track; `get_version` adds dependencies for one version.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=crates%2Flist-versions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=crates%2Flist-versions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "crates/list-versions", "name": "serde"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('crates/list-versions', {'name': 'serde'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("crates/list-versions", {
  "name": "serde"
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
	result, err := c.Run(ctx, "crates/list-versions", sandbase.Params{
		"name": "serde",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/crates/list-versions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string | yes | Crate name exactly as published on crates.io (case-sensitive; `-` and `_` are distinct). Pattern: ^[A-Za-z0-9_-]+$.  |
| `sort` | string |  | Sort.  |
| `cursor` | string |  | `next_cursor` from a previous page (crates.io `seek` token). Pattern: ^[A-Za-z0-9_=-]+$.  |
| `per_page` | number |  | Per page.  |

## Details

This endpoint returns the version history and release tracks for a specific Rust crate. Each version record includes details such as download counts, yank status, Minimum Supported Rust Version (MSRV), checksums, and declared features. It requires the exact crate name and supports pagination and sorting parameters.

### Use cases

- Identify the latest release available on a specific major or minor branch using release tracks.
- Audit a crate's release history to detect yanked versions and compiler edition changes.
- Retrieve package checksums and archive sizes to verify release integrity in build systems.
- Analyze version-level download numbers to track user adoption across historical releases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/crates/list-versions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "serde"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | `next_cursor` from a previous page (crates.io `seek` token). Pattern: ^[A-Za-z0-9_=-]+$. |
| `name` | string | Yes | Crate name exactly as published on crates.io (case-sensitive; `-` and `_` are distinct). Pattern: ^[A-Za-z0-9_-]+$. |
| `per_page` | number | No | Per page. |
| `sort` | string | No | Sort. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "crate": "serde",
  "observed_at_ms": 1798477971323,
  "release_tracks": [
    {
      "highest": "0.0.0",
      "track": "0.0"
    }
  ],
  "sort": "date",
  "source_url": "https://crates.io/api/v1/crates/serde/versions?sort=date&per_page=100&include=release_tracks",
  "total": 317,
  "versions": [
    {
      "bin_names": [],
      "checksum": "8437a8b4601ee770ce0c773480d21c760ee62f8fd64acfa662c4ab70a984f7a9",
      "crate": "serde",
      "crate_size": 83171,
      "created_at": "2026-12-08T22:29:31.624491Z",
      "description": "A generic serialization/deserialization framework",
      "documentation": "https://docs.rs/serde",
      "download_url": "https://crates.io/api/v1/crates/serde/1.0.230/download",
      "downloads": 55993622,
      "edition": "2021",
      "features": [
        {
          "enables": [
            "serde_core/alloc"
          ],
          "name": "alloc"
        }
      ],
      "has_lib": true,
      "homepage": "https://serde.rs",
      "id": 4118835,
      "license": "MIT OR Apache-2.0",
      "lines_of_code": {
        "code": 11540,
        "comments": 293
      },
      "num": "1.0.230",
      "published_by": {
        "avatar": "https://avatars.githubusercontent.com/u/1940490?v=4",
        "id": 3618,
        "login": "dtolnay",
        "name": "David Tolnay",
        "url": "https://github.com/dtolnay"
      },
      "repository": "https://github.com/serde-rs/serde",
      "rust_version": "1.71",
      "trusted_publishing": false,
      "updated_at": "2026-12-08T22:29:31.624491Z",
      "version_url": "https://crates.io/crates/serde/1.0.230",
      "yank_message": null,
      "yanked": false
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `release_tracks[].track` | The major and minor release branch identifier, such as '0.2' or '1.0'. |
| `release_tracks[].highest` | The highest SemVer release number published within that specific track. |
| `versions[].num` | The SemVer string identifying the published crate release. |
| `versions[].yanked` | Boolean flag indicating whether the version has been yanked and hidden from automatic resolution. |
| `versions[].crate_size` | The size of the compressed crate archive file in bytes. |
| `versions[].downloads` | The total number of downloads recorded for this specific version. |
| `versions[].checksum` | The SHA-256 hash of the crate archive file. |
| `versions[].rust_version` | The Minimum Supported Rust Version (MSRV) declared for the release. |
| `versions[].features[].name` | The name of a Cargo feature flag declared by this version. |

### Notes

- The crate `name` parameter is case-sensitive, and hyphens (`-`) and underscores (`_`) are treated as distinct characters.
- Results are paginated using `per_page` and an opaque seek string passed via `cursor`.
- This endpoint lists version metadata without dependencies; use [crates/get-version](get-version.md) to inspect dependencies for an individual release.
- Data comes from crates.io and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/crates/list-versions.json`](../../../catalog/models/crates/list-versions.json) · Store page: https://www.sandbase.ai/model/crates/list-versions
