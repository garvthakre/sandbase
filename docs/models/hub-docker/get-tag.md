# Docker Hub Tag Details API: pricing, parameters and code examples

`hub-docker/get-tag` · data API · Docker Hub · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/docker-hub.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hub-docker%2Fget-tag#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a tag such as `latest` to its digests and supported architectures, or check when a specific tag was last pushed.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hub-docker%2Fget-tag#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hub-docker%2Fget-tag#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hub-docker/get-tag", "repository": "nginx", "tag": "latest"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hub-docker/get-tag', {'repository': 'nginx', 'tag': 'latest'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hub-docker/get-tag", {
  "repository": "nginx",
  "tag": "latest"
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
	result, err := c.Run(ctx, "hub-docker/get-tag", sandbase.Params{
		"repository": "nginx",
		"tag": "latest",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hub-docker/get-tag` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tag` | string | yes | Tag name exactly as Docker Hub lists it (e.g. `latest`, `1.29.1-alpine`). Pattern: ^[A-Za-z0-9_][A-Za-z0-9_.-]*$.  |
| `namespace` | string |  | Docker Hub namespace: an organization or user name; `library` for Docker Official Images. Pattern: ^[a-z0-9]+(?:[._-][a-z0-9]+)*$.  |
| `repository` | string | yes | Repository name within the namespace (e.g. `nginx`, `grafana`). Pattern: ^[a-z0-9]+(?:[._-][a-z0-9]+)*$.  |

## Details

This API retrieves metadata for a specific tag within a Docker Hub repository. It returns manifest digests, push and pull timestamps, media types, and per-platform image specifications. The endpoint requires a namespace, a repository name, and the exact tag name.

### Use cases

- Resolving a mutable tag like latest to its immutable manifest digest.
- Checking which CPU architectures and operating systems are supported by a specific release.
- Verifying the timestamp and size of an image before initiating deployment workflows.
- Monitoring tag status and identifying the user account that published the last update.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hub-docker/get-tag" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"repository": "nginx", "tag": "latest"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `namespace` | string | No | Docker Hub namespace: an organization or user name; `library` for Docker Official Images. Pattern: ^[a-z0-9]+(?:[._-][a-z0-9]+)*$. |
| `repository` | string | Yes | Repository name within the namespace (e.g. `nginx`, `grafana`). Pattern: ^[a-z0-9]+(?:[._-][a-z0-9]+)*$. |
| `tag` | string | Yes | Tag name exactly as Docker Hub lists it (e.g. `latest`, `1.29.1-alpine`). Pattern: ^[A-Za-z0-9_][A-Za-z0-9_.-]*$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content_type": "image",
  "digest": "sha256:d7651a0bea498cc758e97b83fd83bfd43971169f4a5ef8009ccda1cec48813e7",
  "full_size": 64035074,
  "id": 19451,
  "images": [
    {
      "architecture": "amd64",
      "digest": "sha256:144b24fd704def7924df78fac0fc838b95c576bdf332d36884b285eca2a010ad",
      "last_pulled": "2026-12-28T16:11:19.732170016Z",
      "last_pushed": "2026-12-19T07:50:20.990066384Z",
      "os": "linux",
      "os_version": null,
      "size": 64035074,
      "status": "active",
      "variant": null
    }
  ],
  "last_updated": "2026-12-19T10:52:22.665516Z",
  "last_updater_username": "doijanky",
  "media_type": "application/vnd.oci.image.index.v1+json",
  "name": "latest",
  "namespace": "library",
  "observed_at_ms": 1798475372059,
  "repository": "nginx",
  "source_url": "https://hub.docker.com/v2/repositories/library/nginx/tags/latest",
  "tag_last_pulled": "2026-12-28T16:19:12.46235661Z",
  "tag_last_pushed": "2026-12-19T10:52:22.665516Z",
  "tag_status": "active",
  "url": "https://hub.docker.com/_/nginx/tags?name=latest",
  "v2": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `digest` | The overall manifest list or image manifest SHA-256 digest string. |
| `media_type` | The MIME type of the image manifest or manifest list, such as an OCI image index. |
| `tag_last_pushed` | The ISO 8601 UTC timestamp indicating when the tag was most recently pushed. |
| `last_updater_username` | The Docker Hub username of the account that last updated the tag. |
| `images[].architecture` | The target CPU architecture for the image, such as amd64, 386, or ppc64le. |
| `images[].os` | The operating system for the specific image build, such as linux. |
| `images[].digest` | The specific SHA-256 content digest for that platform's image layer manifest. |
| `images[].size` | The uncompressed or compressed layer size for that platform's image in bytes. |

### Notes

- For Docker Official Images, set the namespace parameter to 'library'.
- Tag names must match Docker tag syntax and are case-sensitive.
- To discover available tag names for a repository before calling this endpoint, use [hub-docker/list-tags](list-tags.md).
- Data comes from Docker Hub and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hub-docker/get-tag.json`](../../../catalog/models/hub-docker/get-tag.json) · Store page: https://www.sandbase.ai/model/hub-docker/get-tag
