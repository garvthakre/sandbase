# Docker Hub Search Images API: pricing, parameters and code examples

`hub-docker/search-images` · data API · Docker Hub · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/docker-hub.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hub-docker%2Fsearch-images#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find container images by name or words before reading a repository or its tags; filter to official images, a CPU architecture or a category.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hub-docker%2Fsearch-images#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hub-docker%2Fsearch-images#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hub-docker/search-images", "query": "nginx"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hub-docker/search-images', {'query': 'nginx'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hub-docker/search-images", {
  "query": "nginx"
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
	result, err := c.Run(ctx, "hub-docker/search-images", sandbase.Params{
		"query": "nginx",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hub-docker/search-images` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Sort key; omit for Docker Hub's relevance order.  |
| `type` | string |  | Catalog type filter as the Hub UI sends it: `image`, `extension`, `plugin`, `dhi`, `model`, `sbx_kit`, `compose`, `helm`. Observed with results: `image`, `extension`, `dhi`.  |
| `order` | string |  | Sort direction (used with `sort`); Docker Hub defaults to `desc`.  |
| `query` | string |  | Search text. May be empty when at least one filter is given.  |
| `badges` | array |  | Badge filter; several values are OR-ed.  |
| `cursor` | string |  | `next_cursor` from a previous page (the `from` offset). Pattern: ^[0-9]+$.  |
| `page_size` | number |  | Hits per page.  |
| `categories` | array |  | Category slugs from `list_categories` (e.g. `databases-and-storage`).  |
| `architectures` | array |  | CPU architecture filter: `amd64`, `arm64`, `arm`, `386`, `ppc64le`, `s390x`, `riscv64`, `mips64le`.  |
| `operating_systems` | array |  | Operating system filter.  |

## Details

This API searches Docker Hub's public catalog of container images, Docker Hardened Images, and desktop extensions. It returns matching records with publisher information, repository slugs, pull and star metrics, and platform support details. Requests require a search query or at least one filter such as badge, architecture, operating system, or category.

### Use cases

- Find official or verified publisher images for a specific technology prior to fetching tags.
- Discover container images that support non-x86 CPU architectures like ARM64 or s390x.
- Search specifically for Docker Hardened Images meeting compliance criteria.
- Identify popular repositories in a category sorted by cumulative pull counts or star counts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hub-docker/search-images" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "nginx"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `architectures` | array<string> | No | CPU architecture filter: `amd64`, `arm64`, `arm`, `386`, `ppc64le`, `s390x`, `riscv64`, `mips64le`. |
| `badges` | array<string> | No | Badge filter; several values are OR-ed. |
| `categories` | array<string> | No | Category slugs from `list_categories` (e.g. `databases-and-storage`). |
| `cursor` | string | No | `next_cursor` from a previous page (the `from` offset). Pattern: ^[0-9]+$. |
| `operating_systems` | array<string> | No | Operating system filter. |
| `order` | string | No | Sort direction (used with `sort`); Docker Hub defaults to `desc`. |
| `page_size` | number | No | Hits per page. |
| `query` | string | No | Search text. May be empty when at least one filter is given. |
| `sort` | string | No | Sort key; omit for Docker Hub's relevance order. |
| `type` | string | No | Catalog type filter as the Hub UI sends it: `image`, `extension`, `plugin`, `dhi`, `model`, `sbx_kit`, `compose`, `helm`. Observed with results: `image`, `extension`, `dhi`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "from": 0,
  "next_cursor": "25",
  "observed_at_ms": 1798478089992,
  "page_size": 25,
  "query": "nginx",
  "results": [
    {
      "additional_metadata": {
        "els_available": true,
        "fips_compliant": true,
        "has_security_attestations": false,
        "stig_certified": true,
        "tools": [],
        "url": "https://nginx.org/"
      },
      "architectures": [
        {
          "label": "x86-64",
          "name": "amd64"
        }
      ],
      "archived": false,
      "badge": "hardened",
      "categories": [
        {
          "name": "Web servers",
          "slug": "Web servers"
        }
      ],
      "content_types": [
        "image"
      ],
      "created_at": "2025-03-13T08:09:23.111065Z",
      "extension_reviewed": false,
      "id": "dhi/nginx",
      "logo_url": "https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/nginx/live/logo-1798460517897",
      "media_types": [
        "application/vnd.oci.image.index.v1+json"
      ],
      "name": "Nginx",
      "namespace": null,
      "operating_systems": [
        {
          "label": "Linux",
          "name": "linux"
        }
      ],
      "publisher": {
        "id": "b3ca4e261ea244c3a662a24602a90a2a",
        "name": "dhi"
      },
      "pull_count": 11040218,
      "pull_count_display": "10M+",
      "repository": null,
      "short_description": "nginx (\"engine x\") is an HTTP web server, reverse proxy, content cache, load balancer, TCP/UDP proxy server, and mail proxy server.",
      "slug": "dhi/nginx",
      "star_count": 0,
      "type": "dhi",
      "updated_at": "2026-12-28T06:16:44.00486203Z",
      "url": "https://hub.docker.com/hardened-images/catalog/dhi/nginx"
    }
  ],
  "source_url": "https://hub.docker.com/api/search/v4?query=nginx&from=0&size=25",
  "total": 298228
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of catalog items matching the search query and filters. |
| `next_cursor` | String offset integer to pass as the `cursor` parameter on the next page request. |
| `results[].id` | Unique catalog item identifier, often formatted as `namespace/repository` or `type/name`. |
| `results[].namespace` | Account or organization namespace for standard images, or null for certain hardened/catalog types. |
| `results[].repository` | Repository name within the namespace, or null for non-standard catalog types. |
| `results[].badge` | Catalog badge classification, such as `official`, `verified_publisher`, or `hardened`. |
| `results[].pull_count` | Exact lifetime download count recorded for the repository or image. |
| `results[].architectures[].name` | System architecture identifier, such as `amd64`, `arm64`, or `ppc64le`. |
| `results[].operating_systems[].name` | Target operating system identifier, such as `linux`. |
| `results[].updated_at` | ISO 8601 UTC timestamp indicating when the repository or catalog listing was last updated. |

### Notes

- Pagination uses numeric offset indexing; set `cursor` to the `next_cursor` value from the preceding response to fetch the next set of results.
- The `query` parameter is optional only if at least one filter parameter (such as `badges`, `architectures`, or `categories`) is supplied.
- Returned `namespace` and `repository` strings can be used as inputs for [hub-docker/get-repository](get-repository.md) and [hub-docker/list-tags](list-tags.md).
- Valid category values for the `categories` filter array can be found using [hub-docker/list-categories](list-categories.md).
- Data comes from Docker Hub and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hub-docker/search-images.json`](../../../catalog/models/hub-docker/search-images.json) · Store page: https://www.sandbase.ai/model/hub-docker/search-images
