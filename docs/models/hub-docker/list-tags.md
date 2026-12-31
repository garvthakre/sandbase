# Docker Hub Repository Tags API: pricing, parameters and code examples

`hub-docker/list-tags` · data API · Docker Hub · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/docker-hub.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hub-docker%2Flist-tags#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List or filter the tags of an image, see which architectures each tag supports and when it was last pushed, and pick a tag or digest for `get_tag` or `get_image_vulnerability_summary`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hub-docker%2Flist-tags#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hub-docker%2Flist-tags#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hub-docker/list-tags", "repository": "nginx"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hub-docker/list-tags', {'repository': 'nginx'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hub-docker/list-tags", {
  "repository": "nginx"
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
	result, err := c.Run(ctx, "hub-docker/list-tags", sandbase.Params{
		"repository": "nginx",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hub-docker/list-tags` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string |  | Substring filter on the tag name (e.g. `alpine`). Pattern: ^[A-Za-z0-9_.-]+$.  |
| `cursor` | string |  | `next_cursor` from a previous page (the 1-based page number). Pattern: ^[0-9]+$.  |
| `ordering` | string |  | `last_updated` (newest first, Docker Hub's default), `-last_updated` (oldest first) or `name`.  |
| `namespace` | string |  | Docker Hub namespace: an organization or user name; `library` for Docker Official Images. Pattern: ^[a-z0-9]+(?:[._-][a-z0-9]+)*$.  |
| `page_size` | number |  | Records per page (Docker Hub clamps anything above 100 to 100).  |
| `repository` | string | yes | Repository name within the namespace (e.g. `nginx`, `grafana`). Pattern: ^[a-z0-9]+(?:[._-][a-z0-9]+)*$.  |

## Details

This API lists tags for a specified Docker Hub repository along with manifest digests, image sizes, and multi-architecture platform details. It requires a repository name and accepts an optional namespace, substring filter, sorting order, and pagination parameters.

### Use cases

- Find the most recent image tags pushed to an official or private repository.
- Check which CPU architectures and operating systems are supported by a specific tag.
- Obtain manifest digests to query vulnerability reports using [hub-docker/get-image-vulnerability-summary](get-image-vulnerability-summary.md).
- Filter for specific distribution variants like alpine or trixie within a repository's release history.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hub-docker/list-tags" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"repository": "nginx"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | `next_cursor` from a previous page (the 1-based page number). Pattern: ^[0-9]+$. |
| `name` | string | No | Substring filter on the tag name (e.g. `alpine`). Pattern: ^[A-Za-z0-9_.-]+$. |
| `namespace` | string | No | Docker Hub namespace: an organization or user name; `library` for Docker Official Images. Pattern: ^[a-z0-9]+(?:[._-][a-z0-9]+)*$. |
| `ordering` | string | No | `last_updated` (newest first, Docker Hub's default), `-last_updated` (oldest first) or `name`. |
| `page_size` | number | No | Records per page (Docker Hub clamps anything above 100 to 100). |
| `repository` | string | Yes | Repository name within the namespace (e.g. `nginx`, `grafana`). Pattern: ^[a-z0-9]+(?:[._-][a-z0-9]+)*$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "namespace": "library",
  "next_cursor": "2",
  "observed_at_ms": 1798475374633,
  "page": 1,
  "page_size": 25,
  "repository": "nginx",
  "source_url": "https://hub.docker.com/v2/repositories/library/nginx/tags?page_size=25&page=1",
  "tags": [
    {
      "content_type": "image",
      "digest": "sha256:ce19b4fca0fc70ae4e03b71d56d3be6703f458e6a778ce87c7380b37550be5e5",
      "full_size": 75901261,
      "id": 1037391032,
      "images": [
        {
          "architecture": "amd64",
          "digest": "sha256:4167e68c413d476c0f68762c4edbb7f903a2e0234852338004a804e8d6e27d8d",
          "last_pulled": "2026-12-28T16:17:41.894460253Z",
          "last_pushed": "2026-12-19T07:51:43.981349977Z",
          "os": "linux",
          "os_version": null,
          "size": 75901261,
          "status": "active",
          "variant": null
        }
      ],
      "last_updated": "2026-12-24T07:52:17.249017Z",
      "last_updater_username": "doijanky",
      "media_type": "application/vnd.oci.image.index.v1+json",
      "name": "stable-trixie-perl",
      "tag_last_pulled": "2026-12-28T16:23:15.441623089Z",
      "tag_last_pushed": "2026-12-24T07:52:17.249017Z",
      "tag_status": "active",
      "v2": true
    }
  ],
  "total": 1465
}
```

### Response fields

| Field | Meaning |
|---|---|
| `tags[].name` | The tag name assigned to the container image (e.g., stable-perl). |
| `tags[].digest` | The SHA-256 digest of the tag manifest or multi-architecture index. |
| `tags[].full_size` | Total compressed size of the image artifact in bytes. |
| `tags[].last_updated` | ISO 8601 UTC timestamp indicating when the tag was last modified or pushed. |
| `tags[].last_updater_username` | Docker Hub username of the account that last pushed or updated the tag. |
| `tags[].images[].architecture` | Target CPU architecture for the platform-specific image variant (e.g., amd64, ppc64le, 386). |
| `tags[].images[].os` | Target operating system for the image variant (e.g., linux). |
| `tags[].images[].digest` | The SHA-256 digest for the specific platform image layer manifest. |
| `next_cursor` | String containing the 1-based page number to pass as cursor for the subsequent page of results. |
| `total` | Total count of tags available in the repository matching the query. |

### Notes

- When querying official images, set `namespace` to `library`.
- Pagination uses `cursor`, which corresponds to the 1-based page number returned in `next_cursor`.
- The `page_size` parameter determines records per page and is capped at 100 by Docker Hub.
- Retrieve detailed metadata for a single tag by passing its name to [hub-docker/get-tag](get-tag.md).
- Data comes from Docker Hub and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hub-docker/list-tags.json`](../../../catalog/models/hub-docker/list-tags.json) · Store page: https://www.sandbase.ai/model/hub-docker/list-tags
