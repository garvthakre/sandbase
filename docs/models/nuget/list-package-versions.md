# NuGet List Package Versions API: pricing, parameters and code examples

`nuget/list-package-versions` · data API · NuGet · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nuget.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nuget%2Flist-package-versions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get the complete, lightweight version history of a .NET package without fetching full dependency metadata.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nuget%2Flist-package-versions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nuget%2Flist-package-versions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nuget/list-package-versions", "package_id": "Newtonsoft.Json"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nuget/list-package-versions', {'package_id': 'Newtonsoft.Json'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nuget/list-package-versions", {
  "package_id": "Newtonsoft.Json"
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
	result, err := c.Run(ctx, "nuget/list-package-versions", sandbase.Params{
		"package_id": "Newtonsoft.Json",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nuget/list-package-versions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Pasted nuget.org package URL.  |
| `package_id` | string |  | NuGet package ID (case-insensitive, e.g. Newtonsoft.Json).  |
| `include_prerelease` | boolean |  | Include prerelease versions. Defaults to true.  |

## Details

This API returns the complete list of published version strings for a specified NuGet package in ascending order. It provides quick access to the latest overall release, the latest stable release, and total version counts without downloading full package metadata. Requests require either a package ID or a nuget.org package URL, with an optional parameter to exclude prerelease versions.

### Use cases

- Checking whether a newer stable release is available for an existing .NET dependency.
- Populating version selection dropdowns in dependency management tools.
- Verifying that a specific legacy package version is still published before initiating a build.
- Auditing the release history and version progression of third-party packages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nuget/list-package-versions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"package_id": "Newtonsoft.Json"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_prerelease` | boolean | No | Include prerelease versions. Defaults to true. |
| `package_id` | string | No | NuGet package ID (case-insensitive, e.g. Newtonsoft.Json). |
| `url` | string | No | Pasted nuget.org package URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "id": "Newtonsoft.Json",
  "latest_stable_version": "13.0.4",
  "latest_version": "14.0.1-beta2",
  "package_url": "https://www.nuget.org/packages/Newtonsoft.Json",
  "total_versions": 86,
  "versions": [
    "3.5.8"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique case-insensitive package identifier on NuGet. |
| `latest_stable_version` | The version string of the most recent release that contains no prerelease tags. |
| `latest_version` | The version string of the newest published release, including prerelease builds. |
| `package_url` | The direct web URL to the package details page on nuget.org. |
| `total_versions` | The total count of versions returned in the versions array. |
| `versions[]` | A published version string for the package, ordered in ascending sequence. |

### Notes

- You can identify the target package by passing either a case-insensitive `package_id` or a full nuget.org `url`.
- Set `include_prerelease` to `false` to filter out alpha, beta, and release candidate versions.
- To retrieve complete package details including author, license, and dependencies, use [nuget/get-package](get-package.md).
- Data comes from NuGet and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nuget/list-package-versions.json`](../../../catalog/models/nuget/list-package-versions.json) · Store page: https://www.sandbase.ai/model/nuget/list-package-versions
