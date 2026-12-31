# npm Package Metadata API: pricing, parameters and code examples

`npm/get-package` · data API · npm · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/npm.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=npm%2Fget-package#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up an npm package by name or pasted npmjs.com URL: what it is, who maintains it, which versions exist and which tag points where.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=npm%2Fget-package#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=npm%2Fget-package#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "npm/get-package", "name": "express"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('npm/get-package', {'name': 'express'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("npm/get-package", {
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
	result, err := c.Run(ctx, "npm/get-package", sandbase.Params{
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

Same call via the path form: `POST /v1/api/npm/get-package` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted https://www.npmjs.com/package/{name} URL; alternative to `name`.  |
| `name` | string |  | Package name as on npm, e.g. `express` or `@types/node` (scoped names unencoded). Pattern: ^(@[A-Za-z0-9~-][A-Za-z0-9._~-]*/)?[A-Za-z0-9~-][A-Za-z0-9._~-]*$.  |
| `include_readme` | boolean |  | Also return the README markdown (often tens of KB).  |
| `include_versions` | boolean |  | Also return `versions[]` (one entry per published version; thousands for long-lived packages).  |

## Details

This API retrieves metadata for an npm package, including its description, license, maintainers, release timestamps, and distribution tags. You can query packages using either their package name (such as `express` or scoped `@types/node`) or a direct npm package URL. Optional parameters allow including the complete version history or full README text.

### Use cases

- Inspect current distribution tags and latest published releases for a package.
- Check package metadata such as maintainers, licenses, and repository URLs for security auditing.
- Determine the total release count and proportion of deprecated versions before adding a dependency.
- Track package update timestamps to check if a project is actively maintained.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/npm/get-package" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "express"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_readme` | boolean | No | Also return the README markdown (often tens of KB). |
| `include_versions` | boolean | No | Also return `versions[]` (one entry per published version; thousands for long-lived packages). |
| `name` | string | No | Package name as on npm, e.g. `express` or `@types/node` (scoped names unencoded). Pattern: ^(@[A-Za-z0-9~-][A-Za-z0-9._~-]*/)?[A-Za-z0-9~-][A-Za-z0-9._~-]*$. |
| `url` | string | No | A pasted https://www.npmjs.com/package/{name} URL; alternative to `name`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "author": "TJ Holowaychuk",
  "bugs_url": "https://github.com/expressjs/express/issues",
  "created": "2010-12-29T19:38:25.450Z",
  "deprecated_version_count": 173,
  "description": "Fast, unopinionated, minimalist web framework",
  "dist_tags": [
    {
      "tag": "latest",
      "version": "5.3.0"
    }
  ],
  "homepage": "https://expressjs.com/",
  "keywords": [
    "express"
  ],
  "latest_published_at": "2026-10-09T12:56:54.505Z",
  "latest_version": "5.3.0",
  "license": "MIT",
  "maintainers": [
    "wesleytodd"
  ],
  "modified": "2026-11-07T17:35:30.254Z",
  "name": "express",
  "observed_at_ms": 1797263143739,
  "package_url": "https://www.npmjs.com/package/express",
  "repository_url": "git+https://github.com/expressjs/express.git",
  "scope": null,
  "source_url": "https://registry.npmjs.org/express",
  "version_count": 290
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The npm package name, including scope if applicable. |
| `description` | A brief text summary of the package from its package manifest. |
| `dist_tags[].tag` | The distribution tag label, such as 'latest' or 'beta'. |
| `dist_tags[].version` | The semver release version mapped to this distribution tag. |
| `version_count` | The total number of versions published to the registry for this package. |
| `deprecated_version_count` | The number of published versions that have been flagged as deprecated. |
| `latest_published_at` | The ISO 8601 timestamp indicating when the latest version was published. |
| `maintainers[]` | The npm usernames of current maintainers who have publishing access. |
| `license` | The SPDX license identifier declared for the package. |

### Notes

- You must supply either `name` or `url`; scoped packages should be unencoded in the `name` field (e.g., `@types/node`).
- Setting `include_versions` or `include_readme` to `true` increases response payload sizes significantly for large packages.
- To retrieve dependency trees, metadata, or tarball URLs for a single specific release, use [npm/get-package-version](get-package-version.md).
- Data comes from npm and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/npm/get-package.json`](../../../catalog/models/npm/get-package.json) · Store page: https://www.sandbase.ai/model/npm/get-package
