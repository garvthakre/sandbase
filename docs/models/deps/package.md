# deps.dev Package API: pricing, parameters and code examples

`deps/package` · data API · deps.dev · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/deps-dev.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=deps%2Fpackage#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List the versions of a known package, find its default (latest) version, or check whether a version is deprecated.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=deps%2Fpackage#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=deps%2Fpackage#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "deps/package", "name": "requests", "system": "pypi"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('deps/package', {'name': 'requests', 'system': 'pypi'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("deps/package", {
  "name": "requests",
  "system": "pypi"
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
	result, err := c.Run(ctx, "deps/package", sandbase.Params{
		"name": "requests",
		"system": "pypi",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/deps/package` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string | yes | Package name exactly as the registry spells it: npm scopes (`@crawlee/puppeteer`), Go module paths (`github.com/gorilla/mux`), Maven `group:artifact` coordinates (`com.google.guava:guava`).  |
| `limit` | number |  | Most recent versions to return (default 100, max 5000). The response says when it cut the list.  |
| `system` | string | yes | Ecosystem: npm, pypi, go, maven, cargo, nuget or rubygems (either case).  |

## Details

This API returns version history and metadata for a package across supported open-source ecosystems. It requires the package registry system and the exact package name, and it optionally accepts a limit on the number of returned versions.

### Use cases

- Identify the current default release version of a given dependency.
- Check whether a specific published version has been marked as deprecated.
- Inspect release timelines and publication dates across all versions of a package.
- Enumerate all available version strings before querying deeper version-level metadata.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/deps/package" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "requests", "system": "pypi"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Most recent versions to return (default 100, max 5000). The response says when it cut the list. |
| `name` | string | Yes | Package name exactly as the registry spells it: npm scopes (`@crawlee/puppeteer`), Go module paths (`github.com/gorilla/mux`), Maven `group:artifact` coordinates (`com.google.guava:guava`). |
| `system` | string | Yes | Ecosystem: npm, pypi, go, maven, cargo, nuget or rubygems (either case). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "default_version": "2.34.2",
  "name": "requests",
  "observed_at_ms": 1798477986985,
  "returned_count": 100,
  "source_url": "https://api.deps.dev/v3/systems/pypi/packages/requests",
  "system": "PYPI",
  "url": "https://deps.dev/pypi/requests",
  "version_count": 161,
  "versions": [
    {
      "deprecated_reason": null,
      "is_default": true,
      "is_deprecated": false,
      "published_at": "2026-05-14T19:25:26Z",
      "url": "https://deps.dev/pypi/requests/2.34.2",
      "version": "2.34.2"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `default_version` | The version string designated as the package's default or latest release. |
| `system` | The package ecosystem name normalized to uppercase (for example, PYPI or NPM). |
| `version_count` | The total number of published versions recorded for this package. |
| `returned_count` | The number of version entries included in the current response. |
| `observed_at_ms` | The timestamp when the package record was snapshot, in milliseconds since the Unix epoch. |
| `versions[].version` | The version string identifier for the release. |
| `versions[].published_at` | The ISO 8601 UTC timestamp indicating when the version was published. |
| `versions[].is_default` | True if this release represents the default version of the package. |
| `versions[].is_deprecated` | True if this version has been marked as deprecated by its maintainers. |
| `versions[].deprecated_reason` | The reason provided for deprecation, or null if the version is not deprecated. |

### Notes

- The system parameter accepts npm, pypi, go, maven, cargo, nuget, or rubygems in either uppercase or lowercase.
- Package names must match registry naming conventions, such as Maven group and artifact pairs (group:artifact), Go module paths (github.com/user/repo), or npm scopes (@scope/pkg).
- Results return the newest versions first; use limit to adjust the number returned between 1 and 5000 (default 100).
- To look up licenses, dependency trees, and provenance for a single release, use [deps/version](version.md).
- Data comes from deps.dev and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/deps/package.json`](../../../catalog/models/deps/package.json) · Store page: https://www.sandbase.ai/model/deps/package
