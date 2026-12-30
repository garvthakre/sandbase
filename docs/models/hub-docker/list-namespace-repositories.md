# Docker Hub List Namespace Repositories API: pricing, parameters and code examples

`hub-docker/list-namespace-repositories` · data API · Docker Hub · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/docker-hub.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hub-docker%2Flist-namespace-repositories#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List public repositories for a Docker Hub namespace. Retrieve metadata, pull counts, star metrics, media types, and storage statistics by namespace.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hub-docker%2Flist-namespace-repositories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hub-docker%2Flist-namespace-repositories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hub-docker/list-namespace-repositories", "namespace": "grafana"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hub-docker/list-namespace-repositories', {'namespace': 'grafana'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hub-docker/list-namespace-repositories", {
  "namespace": "grafana"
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
	result, err := c.Run(ctx, "hub-docker/list-namespace-repositories", sandbase.Params{
		"namespace": "grafana",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hub-docker/list-namespace-repositories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | `next_cursor` from a previous page (the 1-based page number). Pattern: ^[0-9]+$.  |
| `ordering` | string |  | `last_updated`: most recently pushed first. Omit for Docker Hub's default order.  |
| `namespace` | string | yes | Docker Hub namespace: an organization or user name; `library` for Docker Official Images. Pattern: ^[a-z0-9]+(?:[._-][a-z0-9]+)*$.  |
| `page_size` | number |  | Records per page (Docker Hub clamps anything above 100 to 100).  |

## Details

This API retrieves a paginated list of public repositories belonging to a specified Docker Hub namespace, which can be an organization, a user, or 'library' for Docker Official Images. It requires the namespace identifier and supports optional parameters for sorting and pagination size. The returned payload includes repository metadata, activity metrics, media types, and storage statistics.

### Use cases

- Catalog all container images published by a specific organization or vendor.
- Identify stale or archived repositories within a namespace by evaluating update timestamps and status descriptions.
- Track repository popularity and adoption across a team's images using pull counts and star metrics.
- Enumerate Docker Official Images under the 'library' namespace before retrieving image tags.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hub-docker/list-namespace-repositories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"namespace": "grafana"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | `next_cursor` from a previous page (the 1-based page number). Pattern: ^[0-9]+$. |
| `namespace` | string | Yes | Docker Hub namespace: an organization or user name; `library` for Docker Official Images. Pattern: ^[a-z0-9]+(?:[._-][a-z0-9]+)*$. |
| `ordering` | string | No | `last_updated`: most recently pushed first. Omit for Docker Hub's default order. |
| `page_size` | number | No | Records per page (Docker Hub clamps anything above 100 to 100). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "namespace": "grafana",
  "next_cursor": "2",
  "observed_at_ms": 1798475373378,
  "page": 1,
  "page_size": 25,
  "repositories": [
    {
      "categories": [
        {
          "name": "Internet of things",
          "slug": "internet-of-things"
        }
      ],
      "content_types": [
        "image"
      ],
      "date_registered": "2015-02-06T09:29:43.405876Z",
      "description": "The official Grafana docker container",
      "full_name": "grafana/grafana",
      "is_private": false,
      "last_modified": "2024-10-16T13:48:34.145251Z",
      "last_updated": "2026-12-28T02:11:20.173138Z",
      "media_types": [
        "application/vnd.docker.container.image.v1+json"
      ],
      "name": "grafana",
      "namespace": "grafana",
      "pull_count": 5442319926,
      "registry_region": {
        "label": "US",
        "name": "us-east-1"
      },
      "repository_type": "image",
      "star_count": 3602,
      "status_description": "active",
      "storage_size": 31335253238663,
      "url": "https://hub.docker.com/r/grafana/grafana"
    }
  ],
  "source_url": "https://hub.docker.com/v2/repositories/grafana/?page_size=25&page=1",
  "total": 195
}
```

### Response fields

| Field | Meaning |
|---|---|
| `next_cursor` | The pagination token representing the next 1-based page number to fetch, or null if no further pages exist. |
| `total` | The total number of public repositories present in the requested namespace. |
| `repositories[].full_name` | The complete repository identifier formatted as 'namespace/repository_name'. |
| `repositories[].pull_count` | The total lifetime number of image pulls recorded for the repository. |
| `repositories[].star_count` | The count of Docker Hub users who have starred the repository. |
| `repositories[].storage_size` | The aggregate storage volume of the repository in bytes. |
| `repositories[].status_description` | The operational state of the repository, such as 'active' or 'archived'. |
| `repositories[].last_updated` | An ISO 8601 UTC timestamp indicating when an image was last pushed or modified in the repository. |
| `repositories[].media_types[]` | MIME type strings representing supported image manifests and specs, such as Docker schema formats or OCI image indices. |

### Notes

- Set `namespace` to `library` to enumerate Docker Official Images; non-existent namespaces return a `not_found` error.
- Pass `next_cursor` as the `cursor` query parameter on subsequent calls to retrieve consecutive pages.
- The `page_size` parameter accepts integers up to 100, and larger values are automatically clamped to 100.
- To inspect specific tags or detailed metadata for a listed image, use [hub-docker/list-tags](list-tags.md) or [hub-docker/get-repository](get-repository.md).
- Data comes from Docker Hub and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hub-docker/list-namespace-repositories.json`](../../../catalog/models/hub-docker/list-namespace-repositories.json) · Store page: https://www.sandbase.ai/model/hub-docker/list-namespace-repositories
