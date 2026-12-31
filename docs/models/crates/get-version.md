# crates.io Version Details API: pricing, parameters and code examples

`crates/get-version` · data API · crates.io · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/crates-io.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=crates%2Fget-version#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Inspect a specific version: what it depends on, who published it and when.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=crates%2Fget-version#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=crates%2Fget-version#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "crates/get-version", "name": "syn", "version": "3.0.12"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('crates/get-version', {'name': 'syn', 'version': '3.0.12'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("crates/get-version", {
  "name": "syn",
  "version": "3.0.12"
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
	result, err := c.Run(ctx, "crates/get-version", sandbase.Params{
		"name": "syn",
		"version": "3.0.12",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/crates/get-version` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted `https://crates.io/crates/{name}` URL (optionally `/{version}`); alternative to `name`.  |
| `name` | string |  | Crate name exactly as published on crates.io (case-sensitive; `-` and `_` are distinct). Alternative to `url`. Pattern: ^[A-Za-z0-9_-]+$.  |
| `version` | string |  | Exact version string as published (e.g. `1.0.229`). Pattern: ^[0-9A-Za-z.+-]+$.  |

## Details

Returns detailed metadata and the full dependency tree for a single published version of a Rust crate from crates.io. Requests require either the exact crate name and version string, or a full crates.io crate URL.

### Use cases

- Audit dependency licenses and version requirements for a specific release.
- Verify tarball checksums and archive sizes during automated build pipelines.
- Inspect the publisher identity and trusted publishing status of a release.
- Check Rust edition compatibility, MSRV (rust_version), and feature flags for a release.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/crates/get-version" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "syn", "version": "3.0.12"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `name` | string | No | Crate name exactly as published on crates.io (case-sensitive; `-` and `_` are distinct). Alternative to `url`. Pattern: ^[A-Za-z0-9_-]+$. |
| `url` | string | No | A pasted `https://crates.io/crates/{name}` URL (optionally `/{version}`); alternative to `name`. |
| `version` | string | No | Exact version string as published (e.g. `1.0.229`). Pattern: ^[0-9A-Za-z.+-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "dependencies": [
    {
      "crate": "anyhow",
      "default_features": true,
      "features": [],
      "kind": "dev",
      "optional": false,
      "req": "^1",
      "target": null
    }
  ],
  "observed_at_ms": 1798477970876,
  "source_url": "https://crates.io/api/v1/crates/syn/3.0.12",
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
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `version.num` | The published version string for this crate release. |
| `version.checksum` | The SHA-256 checksum string for the published crate archive file. |
| `version.crate_size` | The size of the compressed crate archive in bytes. |
| `version.rust_version` | The minimum supported Rust version (MSRV) specified for this release. |
| `version.yanked` | Boolean flag indicating whether this version was yanked from the registry. |
| `version.published_by.login` | The GitHub username of the account that uploaded this release. |
| `dependencies[].crate` | The name of the dependent crate. |
| `dependencies[].req` | The SemVer constraint string specifying which versions of the dependency are accepted. |
| `dependencies[].kind` | The dependency type, such as 'normal', 'dev', or 'build'. |
| `version.features[].name` | The name of a feature flag exposed by this crate version. |

### Notes

- You must identify the crate using either its exact `name` (case-sensitive) or by passing a crates.io `url`.
- Use [crates/list-versions](list-versions.md) if you need to discover available version strings before requesting details.
- The `version.license` field uses standard SPDX expressions (such as 'MIT OR Apache-2.0').
- Data comes from crates.io and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/crates/get-version.json`](../../../catalog/models/crates/get-version.json) · Store page: https://www.sandbase.ai/model/crates/get-version
