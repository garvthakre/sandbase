# Arch Linux Search Packages API: pricing, parameters and code examples

`archlinux/search-packages` · data API · Arch Linux · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/arch-linux.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=archlinux%2Fsearch-packages#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding official Arch Linux packages by keyword, repository, architecture, or maintainer.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=archlinux%2Fsearch-packages#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=archlinux%2Fsearch-packages#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "archlinux/search-packages", "query": "curl"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('archlinux/search-packages', {'query': 'curl'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("archlinux/search-packages", {
  "query": "curl"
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
	result, err := c.Run(ctx, "archlinux/search-packages", sandbase.Params{
		"query": "curl",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/archlinux/search-packages` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `arch` | string |  | Optional package architecture filter.  |
| `repo` | string |  | Optional Arch Linux repository filter.  |
| `limit` | number |  | Maximum number of packages to return (default 20).  |
| `query` | string | yes | Search keywords (e.g. 'ripgrep', 'curl', 'linux').  |
| `maintainer` | string |  | Optional Arch Linux maintainer username filter.  |

## Details

This API searches official Arch Linux repository packages using keywords and optional filters. It accepts search terms alongside filters for repository, architecture, maintainer, and result limits. It returns a list of matching packages with their versions, sizes, maintainers, and upstream links.

### Use cases

- Look up whether a specific tool or dependency is available in the official Arch repositories.
- Verify the latest packaged version and architecture support for a package.
- Find all packages maintained by a specific Arch Linux maintainer.
- Filter available software packages within a specific repository like Core or Extra.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/archlinux/search-packages" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "curl"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `arch` | string | No | Optional package architecture filter. |
| `limit` | number | No | Maximum number of packages to return (default 20). |
| `maintainer` | string | No | Optional Arch Linux maintainer username filter. |
| `query` | string | Yes | Search keywords (e.g. 'ripgrep', 'curl', 'linux'). |
| `repo` | string | No | Optional Arch Linux repository filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "packages": [
    {
      "arch": "x86_64",
      "compressed_size": 34018,
      "flag_date": null,
      "installed_size": 100121,
      "last_update": "2026-03-02T10:11:25.086Z",
      "licenses": [
        "MIT"
      ],
      "maintainers": [
        "artafinde"
      ],
      "package_url": "https://archlinux.org/packages/extra/x86_64/coeurl/",
      "pkgbase": "coeurl",
      "pkgdesc": "A simple async wrapper around CURL for C++",
      "pkgname": "coeurl",
      "repo": "extra",
      "upstream_url": "https://nheko.im/nheko-reborn/coeurl",
      "version": "0.3.2-1"
    }
  ],
  "query": "curl",
  "total_results": 23,
  "url": "https://archlinux.org/packages/search/json/?q=curl"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `packages` | List of package records matching the search query and filters. |
| `packages[].pkgname` | Name of the Arch Linux package. |
| `packages[].pkgdesc` | Brief summary of what the package does. |
| `packages[].version` | Full version string of the package, including the pkgrel release suffix. |
| `packages[].repo` | Official repository containing the package, such as core or extra. |
| `packages[].compressed_size` | Download size of the package archive in bytes. |
| `packages[].installed_size` | Unpacked disk space required by the package in bytes. |
| `packages[].last_update` | Timestamp indicating when the package was last updated, in ISO 8601 format. |
| `packages[].maintainers` | List of usernames of the package maintainers. |
| `total_results` | Total number of packages matching the search criteria across all pages. |

### Notes

- By default, the endpoint returns up to 20 packages per request unless modified by the 'limit' parameter.
- Search terms in 'query' match against package names and descriptions.
- For complete metadata on a single specific package, use [archlinux/get-package](get-package.md).
- Data comes from Arch Linux and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/archlinux/search-packages.json`](../../../catalog/models/archlinux/search-packages.json) · Store page: https://www.sandbase.ai/model/archlinux/search-packages
