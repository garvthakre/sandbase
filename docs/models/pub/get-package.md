# pub.dev Package Details API: pricing, parameters and code examples

`pub/get-package` · data API · pub.dev · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pub-dev.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pub%2Fget-package#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Inspecting a specific pub.dev package by name or package URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pub%2Fget-package#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pub%2Fget-package#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pub/get-package", "name": "http"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pub/get-package', {'name': 'http'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pub/get-package", {
  "name": "http"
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
	result, err := c.Run(ctx, "pub/get-package", sandbase.Params{
		"name": "http",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pub/get-package` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pub.dev package URL such as 'https://pub.dev/packages/http'.  |
| `name` | string |  | Exact pub.dev package name (for example, 'http' or 'provider'). Pattern: ^[a-z_][a-z0-9_]*$.  |

## Details

Returns comprehensive metadata, metrics, and dependency details for a single Dart or Flutter package on pub.dev. The endpoint requires either the exact package name or a full pub.dev package URL.

### Use cases

- Check whether a dependency is actively maintained or flagged as discontinued.
- Assess package popularity and maintenance quality via download counts, likes, and pub points.
- Confirm supported Dart or Flutter SDK constraints before adding a dependency to a project.
- Retrieve repository URLs and verified publisher domains for security and compliance audits.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pub/get-package" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "http"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `name` | string | No | Exact pub.dev package name (for example, 'http' or 'provider'). Pattern: ^[a-z_][a-z0-9_]*$. |
| `url` | string | No | A pub.dev package URL such as 'https://pub.dev/packages/http'. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "dependencies": [
    "async"
  ],
  "description": "A composable, multi-platform, Future-based API for HTTP requests.",
  "documentation": null,
  "download_count_30_days": 20453320,
  "granted_points": 160,
  "homepage": null,
  "is_discontinued": false,
  "issue_tracker": null,
  "latest_version": "1.7.0",
  "like_count": 8485,
  "max_points": 160,
  "name": "http",
  "published": "2026-12-10T20:47:16.351550Z",
  "publisher_id": "dart.dev",
  "replaced_by": null,
  "repository": "https://github.com/dart-lang/http/tree/master/pkgs/http",
  "sdk_constraint": "^3.5.0",
  "source_url": "https://pub.dev/api/packages/http",
  "tags": [
    "publisher:dart.dev"
  ],
  "topics": [
    "http"
  ],
  "url": "https://pub.dev/packages/http",
  "version_count": 131
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | Exact name of the package on pub.dev. |
| `latest_version` | Semantic version string of the most recent package release. |
| `dependencies[]` | List of direct package dependencies declared in the latest release pubspec. |
| `download_count_30_days` | Total count of package downloads recorded over the last 30 days. |
| `granted_points` | Number of quality scoring points awarded to the package out of max_points. |
| `is_discontinued` | Boolean flag indicating whether the package has been marked as discontinued. |
| `publisher_id` | Verified publisher domain that owns the package, or null if published by an individual account. |
| `published` | ISO 8601 UTC timestamp indicating when the latest version was published. |
| `sdk_constraint` | Supported Dart SDK version constraint specified in the pubspec. |

### Notes

- You can provide either an exact package `name` (following the pattern `^[a-z_][a-z0-9_]*$`) or a full package `url`.
- Fields such as `documentation`, `homepage`, `issue_tracker`, and `replaced_by` return null when not specified by the maintainer.
- To find packages by keyword or view all historical releases, use [pub/search-packages](search-packages.md) and [pub/get-package-versions](get-package-versions.md).
- Data comes from pub.dev and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pub/get-package.json`](../../../catalog/models/pub/get-package.json) · Store page: https://www.sandbase.ai/model/pub/get-package
