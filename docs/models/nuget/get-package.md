# NuGet Package Details API: pricing, parameters and code examples

`nuget/get-package` · data API · NuGet · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nuget.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nuget%2Fget-package#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Inspect a specific .NET package by package_id or nuget.org URL for its latest release, license, authors, target frameworks, and dependencies.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nuget%2Fget-package#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nuget%2Fget-package#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nuget/get-package", "package_id": "Newtonsoft.Json"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nuget/get-package', {'package_id': 'Newtonsoft.Json'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nuget/get-package", {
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
	result, err := c.Run(ctx, "nuget/get-package", sandbase.Params{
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

Same call via the path form: `POST /v1/api/nuget/get-package` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Pasted nuget.org package URL (e.g. https://www.nuget.org/packages/Newtonsoft.Json).  |
| `limit` | number |  | Maximum recent versions to return, newest first (1 to 200, default 20).  |
| `package_id` | string |  | NuGet package ID (case-insensitive, e.g. Newtonsoft.Json).  |
| `include_prerelease` | boolean |  | Include prerelease versions in the returned versions list. Defaults to false.  |

## Details

This API retrieves metadata, licensing information, and recent version details for a specific .NET NuGet package. It requires either a package ID or a direct nuget.org package URL as input. The response includes package URLs, tags, author details, and per-version dependency groups.

### Use cases

- Verify license expressions and license URLs during automated open-source compliance checks.
- Inspect framework compatibility and dependency groups across recent versions of a package.
- Compare the latest stable release against the overall latest version to detect available updates.
- Retrieve direct .nupkg download URLs for specific package versions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nuget/get-package" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"package_id": "Newtonsoft.Json"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_prerelease` | boolean | No | Include prerelease versions in the returned versions list. Defaults to false. |
| `limit` | number | No | Maximum recent versions to return, newest first (1 to 200, default 20). |
| `package_id` | string | No | NuGet package ID (case-insensitive, e.g. Newtonsoft.Json). |
| `url` | string | No | Pasted nuget.org package URL (e.g. https://www.nuget.org/packages/Newtonsoft.Json). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "authors": [
    "James Newton-King"
  ],
  "description": "Json.NET is a popular high-performance JSON framework for .NET",
  "icon_url": "https://api.nuget.org/v3-flatcontainer/newtonsoft.json/13.0.4/icon",
  "id": "Newtonsoft.Json",
  "latest_stable_version": "13.0.4",
  "latest_version": "14.0.1-beta2",
  "license_expression": "MIT",
  "license_url": "https://www.nuget.org/packages/Newtonsoft.Json/13.0.4/license",
  "package_url": "https://www.nuget.org/packages/Newtonsoft.Json",
  "project_url": "https://www.newtonsoft.com/json",
  "summary": null,
  "tags": [
    "json"
  ],
  "title": "Json.NET",
  "total_versions": 86,
  "versions": [
    {
      "dependency_groups": [
        {
          "dependencies": [],
          "target_framework": ".NETFramework2.0"
        }
      ],
      "is_prerelease": false,
      "listed": true,
      "package_content_url": "https://api.nuget.org/v3-flatcontainer/newtonsoft.json/13.0.4/newtonsoft.json.13.0.4.nupkg",
      "published": "2025-09-16T08:13:09.313+00:00",
      "version": "13.0.4"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique, case-insensitive package identifier. |
| `latest_stable_version` | The version string of the most recent stable release. |
| `latest_version` | The version string of the newest release, which may include prereleases. |
| `license_expression` | The SPDX license identifier declared by the package, such as MIT. |
| `total_versions` | The total number of published versions recorded for this package. |
| `versions[].version` | The semantic version string of the release. |
| `versions[].published` | The ISO 8601 timestamp with timezone offset indicating when the release was published. |
| `versions[].package_content_url` | Direct URL to download the .nupkg binary archive for this version. |
| `versions[].dependency_groups[].target_framework` | The target framework moniker supported by this dependency group, such as .NETFramework2.0. |

### Notes

- Specify the package using either `package_id` or `url`; `package_id` is case-insensitive.
- The `limit` parameter sets how many recent versions to return, accepting an integer from 1 to 200 (default is 20).
- Prerelease versions are excluded from the `versions` array by default unless `include_prerelease` is set to true.
- To look up valid package identifiers by keyword before calling this endpoint, use [nuget/autocomplete-packages](autocomplete-packages.md) or [nuget/search-packages](search-packages.md).
- Data comes from NuGet and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nuget/get-package.json`](../../../catalog/models/nuget/get-package.json) · Store page: https://www.sandbase.ai/model/nuget/get-package
