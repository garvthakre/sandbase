# Arch Linux Package Details API: pricing, parameters and code examples

`archlinux/get-package` · data API · Arch Linux · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/arch-linux.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=archlinux%2Fget-package#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Inspecting detailed metadata and dependencies for a specific official Arch Linux package.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=archlinux%2Fget-package#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=archlinux%2Fget-package#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "archlinux/get-package", "pkgname": "ripgrep", "repo": "extra"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('archlinux/get-package', {'pkgname': 'ripgrep', 'repo': 'extra'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("archlinux/get-package", {
  "pkgname": "ripgrep",
  "repo": "extra"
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
	result, err := c.Run(ctx, "archlinux/get-package", sandbase.Params{
		"pkgname": "ripgrep",
		"repo": "extra",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/archlinux/get-package` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `arch` | string |  | Package architecture (default 'x86_64').  |
| `repo` | string | yes | Repository name (e.g. 'core', 'extra', 'multilib').  |
| `pkgname` | string | yes | Exact Arch Linux package name (e.g. 'curl', 'ripgrep').  |

## Details

The Arch Linux Get Package API retrieves full package metadata directly from official Arch Linux repositories. It requires the package name and repository name, with an optional architecture parameter that defaults to x86_64. The returned data includes version numbers, maintainers, file sizes, licenses, and dependency lists.

### Use cases

- Audit runtime and build-time dependencies before installing an Arch Linux package.
- Monitor package updates and version changes within specific repositories.
- Verify software licenses and upstream project URLs for compliance tracking.
- Estimate storage requirements by checking compressed download and installed byte sizes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/archlinux/get-package" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"pkgname": "ripgrep", "repo": "extra"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `arch` | string | No | Package architecture (default 'x86_64'). |
| `pkgname` | string | Yes | Exact Arch Linux package name (e.g. 'curl', 'ripgrep'). |
| `repo` | string | Yes | Repository name (e.g. 'core', 'extra', 'multilib'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "arch": "x86_64",
  "build_date": "2026-11-25T00:45:21Z",
  "compressed_size": 1466985,
  "conflicts": [],
  "depends": [
    "glibc"
  ],
  "filename": "ripgrep-16.0.0-1-x86_64.pkg.tar.zst",
  "flag_date": null,
  "groups": [],
  "installed_size": 4387381,
  "last_update": "2026-11-26T15:35:26.753Z",
  "licenses": [
    "MIT OR Unlicense"
  ],
  "maintainers": [
    "svenstaro"
  ],
  "makedepends": [
    "rust"
  ],
  "optdepends": [],
  "package_url": "https://archlinux.org/packages/extra/x86_64/ripgrep/",
  "packager": "hcartiaux",
  "pkgbase": "ripgrep",
  "pkgdesc": "A search tool that combines the usability of ag with the raw speed of grep",
  "pkgname": "ripgrep",
  "provides": [],
  "replaces": [],
  "repo": "extra",
  "upstream_url": "https://github.com/BurntSushi/ripgrep",
  "version": "16.0.0-1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `pkgname` | The exact name of the Arch Linux package as a string. |
| `repo` | The repository hosting the package, such as 'core', 'extra', or 'multilib'. |
| `version` | The complete package version string, including the package release number. |
| `compressed_size` | The size of the downloadable compressed package archive in bytes. |
| `installed_size` | The total disk space occupied by the package contents once installed, in bytes. |
| `build_date` | The date and time the package archive was compiled, formatted as an ISO 8601 UTC timestamp. |
| `depends[]` | An array of package names required as direct runtime dependencies. |
| `makedepends[]` | An array of package names required only during the build and compilation process. |
| `licenses[]` | An array of software license strings that govern the distribution of the package. |
| `maintainers[]` | An array of Arch Linux maintainer usernames responsible for maintaining the package. |

### Notes

- The 'arch' parameter defaults to 'x86_64' if not specified in the request.
- Exact values are required for 'repo' and 'pkgname'; use [archlinux/search-packages](search-packages.md) to look up unknown package names across repositories.
- Optional list fields such as 'conflicts', 'optdepends', and 'provides' return empty arrays when no entries exist.
- Data comes from Arch Linux and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/archlinux/get-package.json`](../../../catalog/models/archlinux/get-package.json) · Store page: https://www.sandbase.ai/model/archlinux/get-package
