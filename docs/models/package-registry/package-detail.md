# Package Registry Software Details API: pricing, parameters and code examples

`package-registry/package-detail` · data API · Package Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/package-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=package-registry%2Fpackage-detail#inspect)

**Price:** $0.001 per run in this example (actual price may vary) · **Modes:** sync

Get metadata, dependencies, license information, and release assets for a specific software package using its registry identifier and name.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.001 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=package-registry%2Fpackage-detail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=package-registry%2Fpackage-detail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "package-registry/package-detail", "registry": "npm", "name": "express"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('package-registry/package-detail', {'registry': 'npm', 'name': 'express'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("package-registry/package-detail", {
  "registry": "npm",
  "name": "express"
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
	result, err := c.Run(ctx, "package-registry/package-detail", sandbase.Params{
		"registry": "npm",
		"name": "express",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/package-registry/package-detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string | yes | Package name, such as @types/node on npm or ffmpeg on Homebrew; for open_vsx record publisher and extension, such as ms-python.python. Homebrew names with @, such as python@3.13, are not supported. The official page…  |
| `registry` | string | yes | Registry the package is in: npm, pypi, crates (Rust), rubygems (Ruby), hex (Elixir and Erlang), pub_dev (Dart and Flutter), open_vsx (VS Code compatible extensions) or homebrew.  |

## Details

This endpoint returns technical metadata, dependency lists, project links, and file details for a package across supported developer registries. Requests require specifying the registry type along with the package name or official page URL. An empty result set is returned if the package does not exist.

### Use cases

- Inspect runtime dependencies and version requirements before introducing an external library.
- Verify software licenses and repository links during automated compliance audits.
- Extract latest version numbers and download tarball URLs across different programming ecosystems.
- Check archive sizes and engine compatibility requirements prior to package adoption.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/package-registry/package-detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"registry": "npm", "name": "express"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `registry` | string | Yes | Registry the package is in: npm, pypi, crates (Rust), rubygems (Ruby), hex (Elixir and Erlang), pub_dev (Dart and Flutter), open_vsx (VS Code compatible extensions) or homebrew. |
| `name` | string | Yes | Package name, such as @types/node on npm or ffmpeg on Homebrew; for open_vsx record publisher and extension, such as ms-python.python. Homebrew names with @, such as python@3.13, are not supported. The official page link also works. A package that does not exist returns an empty result. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "package_detail",
  "platform": "package_registry",
  "results": {
    "attribution": "Package metadata and download counts from the public npm Registry API (https://registry.npmjs.org, https://api.npmjs.org). Security audit data is excluded.",
    "dependencies": [
      {
        "name": "qs",
        "requirement": "^6.16.0"
      }
    ],
    "dependency_count": 28,
    "description": "Fast, unopinionated, minimalist web framework",
    "dev_dependency_count": 16,
    "engines": [
      {
        "name": "node",
        "requirement": ">= 18"
      }
    ],
    "file_count": 10,
    "homepage_url": "https://expressjs.com/",
    "issues_url": "https://github.com/expressjs/express/issues",
    "keywords": [
      "express"
    ],
    "license": "Public-Registry-Metadata",
    "name": "express",
    "package_licenses": [
      "MIT"
    ],
    "peer_dependencies": [],
    "platform": "package_registry",
    "publisher": "GitHub Actions",
    "repository_url": "https://github.com/expressjs/express",
    "sha1": "ab72dace89c50c8417bd3f865dad0b4fd1ca1c73",
    "size_bytes": 76638,
    "source": "npm",
    "tarball_url": "https://registry.npmjs.org/express/-/express-5.3.0.tgz",
    "url": "https://www.npmjs.com/package/express",
    "version": "5.3.0"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results.name` | The name of the package. |
| `results.version` | The latest version string of the package. |
| `results.description` | A short summary describing the package functionality. |
| `results.package_licenses[]` | The software licenses declared by the package. |
| `results.dependencies[].name` | The name of a package dependency. |
| `results.dependencies[].requirement` | The semantic version constraints for a package dependency. |
| `results.repository_url` | The web URL pointing to the source code repository. |
| `results.size_bytes` | The unpacked or archive size of the package in bytes. |

### Notes

- Supported registry values are npm, pypi, crates, rubygems, hex, pub_dev, open_vsx, and homebrew.
- For open_vsx, enter both publisher and extension separated by a dot, such as ms-python.python.
- Homebrew package names containing the '@' symbol are not supported.
- Non-existent packages return an empty result.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/package-registry/package-detail.json`](../../../catalog/models/package-registry/package-detail.json) · Store page: https://www.sandbase.ai/model/package-registry/package-detail
