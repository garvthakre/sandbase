# Docker Hub Repository Details API: pricing, parameters and code examples

`hub-docker/get-repository` · data API · Docker Hub · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/docker-hub.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hub-docker%2Fget-repository#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read one image's metadata and README after finding it with `search_images`, or when the user gives a Docker Hub repository name or URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hub-docker%2Fget-repository#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hub-docker%2Fget-repository#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hub-docker/get-repository", "namespace": "grafana", "repository": "grafana"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hub-docker/get-repository', {'namespace': 'grafana', 'repository': 'grafana'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hub-docker/get-repository", {
  "namespace": "grafana",
  "repository": "grafana"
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
	result, err := c.Run(ctx, "hub-docker/get-repository", sandbase.Params{
		"namespace": "grafana",
		"repository": "grafana",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hub-docker/get-repository` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A Docker Hub repository page URL (`https://hub.docker.com/_/nginx` or `https://hub.docker.com/r/grafana/grafana`); exclusive with `repository`.  |
| `namespace` | string |  | Docker Hub namespace: an organization or user name; `library` for Docker Official Images. Pattern: ^[a-z0-9]+(?:[._-][a-z0-9]+)*$.  |
| `repository` | string |  | Repository name within the namespace (e.g. `nginx`, `grafana`). Pattern: ^[a-z0-9]+(?:[._-][a-z0-9]+)*$.  |

## Details

This API retrieves metadata for a single public Docker Hub repository, including its short description, full Markdown README, pull and star metrics, category tags, and modification timestamps. It requires either a namespace and repository name pair or a direct Docker Hub URL.

### Use cases

- Display an image's full Markdown README and usage instructions within an internal developer portal.
- Check repository pull counts and star counts to assess the popularity of a container image before adoption.
- Verify registry settings, such as whether immutable tags are enabled for a target image.
- Retrieve category tags and registration timestamps after discovering an image using search.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hub-docker/get-repository" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"namespace": "grafana", "repository": "grafana"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `namespace` | string | No | Docker Hub namespace: an organization or user name; `library` for Docker Official Images. Pattern: ^[a-z0-9]+(?:[._-][a-z0-9]+)*$. |
| `repository` | string | No | Repository name within the namespace (e.g. `nginx`, `grafana`). Pattern: ^[a-z0-9]+(?:[._-][a-z0-9]+)*$. |
| `url` | string | No | A Docker Hub repository page URL (`https://hub.docker.com/_/nginx` or `https://hub.docker.com/r/grafana/grafana`); exclusive with `repository`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "name": "Security",
      "slug": "security"
    }
  ],
  "collaborator_count": 0,
  "content_types": [
    "image"
  ],
  "date_registered": "2015-02-06T09:29:43.405876Z",
  "description": "The official Grafana docker container",
  "full_description": "# Grafana Docker image\n\n## Run the Grafana Docker container\n\nStart the Docker container by binding Grafana to external port `3000`.\n\n```bash\ndocker run -d --...",
  "full_name": "grafana/grafana",
  "hub_user": "grafana",
  "immutable_tags_enabled": false,
  "is_automated": false,
  "is_private": false,
  "last_modified": "2024-10-16T13:48:34.145251Z",
  "last_updated": "2026-12-28T02:11:20.173138Z",
  "media_types": [
    "application/vnd.docker.container.image.v1+json"
  ],
  "name": "grafana",
  "namespace": "grafana",
  "observed_at_ms": 1798478090235,
  "pull_count": 5442359072,
  "registry_region": {
    "label": "US",
    "name": "us-east-1"
  },
  "repository_type": "image",
  "source_url": "https://hub.docker.com/v2/repositories/grafana/grafana/",
  "star_count": 3602,
  "status": 1,
  "status_description": "active",
  "storage_size": 31335253238663,
  "url": "https://hub.docker.com/r/grafana/grafana"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `full_description` | The full repository documentation and README formatted as Markdown. |
| `pull_count` | Total lifetime download count for images in this repository. |
| `star_count` | Total number of stars the repository has received on Docker Hub. |
| `categories[].name` | Human-readable category label assigned to the repository, such as 'Security' or 'Monitoring & observability'. |
| `immutable_tags_enabled` | Boolean indicating whether tags in this repository cannot be overwritten once pushed. |
| `storage_size` | Total storage footprint of the repository in bytes. |
| `last_updated` | ISO 8601 UTC timestamp of when the repository was last updated or pushed to. |
| `registry_region.name` | Identifier for the cloud region hosting the registry storage, such as 'us-east-1'. |

### Notes

- You can specify the repository either by providing both `namespace` and `repository`, or by passing a complete Docker Hub repository page in `url`.
- Docker Official Images use the namespace `library` (for example, `library/nginx` or `https://hub.docker.com/_/nginx`).
- To inspect individual tags and image digest layers for this repository, use [hub-docker/list-tags](list-tags.md).
- Data comes from Docker Hub and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hub-docker/get-repository.json`](../../../catalog/models/hub-docker/get-repository.json) · Store page: https://www.sandbase.ai/model/hub-docker/get-repository
