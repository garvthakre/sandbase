# deps.dev Dependents API: pricing, parameters and code examples

`deps/dependents` · data API · deps.dev · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/deps-dev.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=deps%2Fdependents#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get direct, indirect, and total downstream dependent counts for any package version by providing the package name, ecosystem, and optional version.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=deps%2Fdependents#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=deps%2Fdependents#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "deps/dependents", "name": "requests", "system": "PYPI"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('deps/dependents', {'name': 'requests', 'system': 'PYPI'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("deps/dependents", {
  "name": "requests",
  "system": "PYPI"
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
	result, err := c.Run(ctx, "deps/dependents", sandbase.Params{
		"name": "requests",
		"system": "PYPI",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/deps/dependents` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string | yes | Package name exactly as the registry spells it: npm scopes (`@crawlee/puppeteer`), Go module paths (`github.com/gorilla/mux`), Maven `group:artifact` coordinates (`com.google.guava:guava`).  |
| `system` | string | yes | Ecosystem: npm, pypi, go, maven, cargo, nuget or rubygems (either case).  |
| `version` | string |  | Version to count dependents for; omit for the package's default (latest) version.  |
| `include_samples` | boolean |  | Also fetch the site's samples of direct and indirect dependents (up to 100 each).  |

## Details

This API returns dependent package statistics for a specific package version, including counts of direct, indirect, and total downstream dependents. It requires the package name and package ecosystem, and optionally accepts a specific version number. If the version is omitted, the API automatically resolves and inspects the default latest version.

### Use cases

- Assess the ecosystem impact and downstream adoption of a specific library release.
- Compare direct versus transitive usage between competing packages in the same ecosystem.
- Inspect sample lists of real-world downstream dependents before introducing breaking changes.
- Monitor whether consumers have migrated to newer versions or remain on legacy releases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/deps/dependents" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "requests", "system": "PYPI", "version": "2.32.5"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_samples` | boolean | No | Also fetch the site's samples of direct and indirect dependents (up to 100 each). |
| `name` | string | Yes | Package name exactly as the registry spells it: npm scopes (`@crawlee/puppeteer`), Go module paths (`github.com/gorilla/mux`), Maven `group:artifact` coordinates (`com.google.guava:guava`). |
| `system` | string | Yes | Ecosystem: npm, pypi, go, maven, cargo, nuget or rubygems (either case). |
| `version` | string | No | Version to count dependents for; omit for the package's default (latest) version. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "dependent_count": 2557,
  "direct_dependent_count": 1653,
  "direct_sample": null,
  "indexed": true,
  "indirect_dependent_count": 917,
  "indirect_sample": null,
  "name": "requests",
  "observed_at_ms": 1798477987393,
  "resolved_default_version": false,
  "source_url": "https://api.deps.dev/v3alpha/systems/pypi/packages/requests/versions/2.32.5:dependents",
  "system": "PYPI",
  "url": "https://deps.dev/pypi/requests/2.32.5/dependents",
  "version": "2.32.5"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `dependent_count` | Total number of downstream packages that depend on this version directly or transitively. |
| `direct_dependent_count` | Number of packages that declare an immediate, direct dependency on this version. |
| `indirect_dependent_count` | Number of packages that depend on this version transitively through another package. |
| `indexed` | Boolean indicating whether dependents have been computed for this version; newly published versions return false and null counts until processed. |
| `direct_sample` | List of up to 100 sample direct dependent packages, populated when include_samples is true or null otherwise. |
| `indirect_sample` | List of up to 100 sample indirect dependent packages, populated when include_samples is true or null otherwise. |
| `observed_at_ms` | Unix timestamp in milliseconds when the dependent calculation was observed. |
| `resolved_default_version` | Boolean indicating whether the version was determined automatically because none was provided in the request. |

### Notes

- The system parameter accepts npm, pypi, go, maven, cargo, nuget, or rubygems in either uppercase or lowercase.
- Package names must follow exact registry conventions, such as npm scopes (@scope/pkg), Go module paths, or Maven group:artifact IDs.
- Setting include_samples to true returns up to 100 direct and 100 indirect dependent package records.
- To retrieve the outbound dependencies declared by a package rather than its inbound dependents, use [deps/dependencies](dependencies.md).
- Data comes from deps.dev and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/deps/dependents.json`](../../../catalog/models/deps/dependents.json) · Store page: https://www.sandbase.ai/model/deps/dependents
