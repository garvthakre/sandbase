# pub.dev Get Package Versions API: pricing, parameters and code examples

`pub/get-package-versions` · data API · pub.dev · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pub-dev.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pub%2Fget-package-versions#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Checking recent releases, archive hashes, or SDK compatibility across versions of a pub.dev package.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pub%2Fget-package-versions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pub%2Fget-package-versions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pub/get-package-versions", "name": "http"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pub/get-package-versions', {'name': 'http'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pub/get-package-versions", {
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
	result, err := c.Run(ctx, "pub/get-package-versions", sandbase.Params{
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

Same call via the path form: `POST /v1/api/pub/get-package-versions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pub.dev package URL.  |
| `name` | string |  | Exact pub.dev package name. Pattern: ^[a-z_][a-z0-9_]*$.  |
| `limit` | number |  | Maximum number of recent versions to return (1-100).  |

## Details

This API returns the release history for a pub.dev package in reverse chronological order, including download links, SHA-256 hashes, and Dart SDK constraints. Requests require either an exact package name or a pub.dev package URL, with an optional limit to restrict the number of versions returned.

### Use cases

- Checking whether a specific package release has been retracted by its author.
- Validating the SHA-256 checksum of a downloaded package archive.
- Evaluating Dart SDK version constraints across recent package releases.
- Monitoring recent release versions to trigger automated dependency upgrades.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pub/get-package-versions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "http"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of recent versions to return (1-100). |
| `name` | string | No | Exact pub.dev package name. Pattern: ^[a-z_][a-z0-9_]*$. |
| `url` | string | No | A pub.dev package URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "name": "http",
  "source_url": "https://pub.dev/api/packages/http",
  "total_versions": 131,
  "versions": [
    {
      "archive_sha256": "79f17b885a65319586e991fd2a5adaf1cb5d42e2a5c284ed9eb214fb7fa0346c",
      "archive_url": "https://pub.dev/api/archives/http-1.7.0.tar.gz",
      "published": "2026-12-10T20:47:16.351550Z",
      "retracted": false,
      "sdk_constraint": "^3.5.0",
      "version": "1.7.0"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The exact identifier of the package on pub.dev. |
| `source_url` | The canonical pub.dev API URL for the package. |
| `total_versions` | The total count of published versions recorded for the package. |
| `versions[]` | List of release objects sorted from newest to oldest. |
| `versions[].version` | The semantic version string of the release. |
| `versions[].published` | The publication timestamp in ISO 8601 format with UTC offset. |
| `versions[].archive_url` | Direct HTTPS URL to download the release archive tarball. |
| `versions[].archive_sha256` | Hex-encoded SHA-256 hash of the package archive file. |
| `versions[].retracted` | Boolean flag indicating whether the version was marked as retracted. |
| `versions[].sdk_constraint` | The Dart SDK environment constraint required by this package version. |

### Notes

- Package names must match the pattern `^[a-z_][a-z0-9_]*$` unless provided as a complete pub.dev package URL.
- The `limit` parameter accepts values from 1 to 100 to control how many recent versions are returned.
- To view general package metadata and publisher information rather than version lists, use [pub/get-package](get-package.md).
- Data comes from pub.dev and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pub/get-package-versions.json`](../../../catalog/models/pub/get-package-versions.json) · Store page: https://www.sandbase.ai/model/pub/get-package-versions
