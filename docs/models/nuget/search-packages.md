# NuGet Search Packages API: pricing, parameters and code examples

`nuget/search-packages` · data API · NuGet · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nuget.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nuget%2Fsearch-packages#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find .NET packages on NuGet by keyword, owner, tag, or package type, with download counts and verified status.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nuget%2Fsearch-packages#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nuget%2Fsearch-packages#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nuget/search-packages", "query": "Newtonsoft.Json"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nuget/search-packages', {'query': 'Newtonsoft.Json'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nuget/search-packages", {
  "query": "Newtonsoft.Json"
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
	result, err := c.Run(ctx, "nuget/search-packages", sandbase.Params{
		"query": "Newtonsoft.Json",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nuget/search-packages` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `skip` | number |  | Number of results to skip for pagination (default 0).  |
| `take` | number |  | Maximum results per page (1 to 100, default 20).  |
| `query` | string | yes | Search query or NuGet qualifier (e.g. Newtonsoft.Json, owner:dotnetfoundation, tags:json).  |
| `prerelease` | boolean |  | Include prerelease versions in results. Defaults to false.  |
| `package_type` | string |  | Optional NuGet package type filter.  |

## Details

This API searches .NET packages registered on NuGet and returns package metadata, publisher details, download metrics, and repository links. It requires a search query that supports plain text or qualifiers such as owner:, author:, and tags:. Optional parameters allow filtering by package type, toggling prerelease versions, and managing pagination.

### Use cases

- Discover open-source .NET libraries by keyword or topic tags.
- List all packages maintained by a specific owner or organization.
- Evaluate package adoption by comparing total download numbers and verified statuses.
- Filter for specific package formats like Dependency or DotnetTool for automated build pipelines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nuget/search-packages" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Newtonsoft.Json"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `package_type` | string | No | Optional NuGet package type filter. |
| `prerelease` | boolean | No | Include prerelease versions in results. Defaults to false. |
| `query` | string | Yes | Search query or NuGet qualifier (e.g. Newtonsoft.Json, owner:dotnetfoundation, tags:json). |
| `skip` | number | No | Number of results to skip for pagination (default 0). |
| `take` | number | No | Maximum results per page (1 to 100, default 20). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "next_skip": 20,
  "packages": [
    {
      "authors": [
        "James Newton-King"
      ],
      "description": "Json.NET is a popular high-performance JSON framework for .NET",
      "icon_url": "https://api.nuget.org/v3-flatcontainer/newtonsoft.json/13.0.4/icon",
      "id": "Newtonsoft.Json",
      "license_url": "https://www.nuget.org/packages/Newtonsoft.Json/13.0.4/license",
      "owners": [
        "dotnetfoundation"
      ],
      "package_types": [
        "Dependency"
      ],
      "package_url": "https://www.nuget.org/packages/Newtonsoft.Json",
      "project_url": "https://www.newtonsoft.com/json",
      "registration_url": "https://api.nuget.org/v3/registration5-gz-semver2/newtonsoft.json/index.json",
      "summary": null,
      "tags": [
        "json"
      ],
      "title": "Json.NET",
      "total_downloads": 10343632908,
      "verified": true,
      "version": "13.0.4",
      "version_count": 53
    }
  ],
  "query": "Newtonsoft.Json",
  "skip": 0,
  "take": 20,
  "total_hits": 1036
}
```

### Response fields

| Field | Meaning |
|---|---|
| `packages[].id` | The unique package identifier string registered on NuGet. |
| `packages[].version` | The latest matching package version string. |
| `packages[].total_downloads` | The total lifetime download count across all published versions. |
| `packages[].verified` | Boolean indicating whether the package ID prefix is verified for the publisher. |
| `packages[].package_types[]` | Package classification type, such as Dependency. |
| `packages[].version_count` | The total number of published versions associated with the package. |
| `total_hits` | The total number of packages matching the query criteria across all pages. |
| `next_skip` | The offset value to pass into the skip parameter to fetch the next set of results. |

### Notes

- Paginate using skip and take; take accepts values from 1 to 100 with a default of 20.
- By default, prerelease versions are excluded; set prerelease to true to include them.
- The query parameter accepts qualifiers such as packageid:, owner:, author:, and tags:.
- To retrieve specific package details without searching, see [nuget/get-package](get-package.md) or view available versions via [nuget/list-package-versions](list-package-versions.md).
- Data comes from NuGet and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nuget/search-packages.json`](../../../catalog/models/nuget/search-packages.json) · Store page: https://www.sandbase.ai/model/nuget/search-packages
