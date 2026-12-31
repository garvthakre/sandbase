# Docker Hub Namespace Profile API: pricing, parameters and code examples

`hub-docker/get-namespace` · data API · Docker Hub · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/docker-hub.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hub-docker%2Fget-namespace#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up profile metadata for any Docker Hub user or organization by namespace, including verification badges, company details, and account creation date.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hub-docker%2Fget-namespace#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hub-docker%2Fget-namespace#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hub-docker/get-namespace", "namespace": "grafana"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hub-docker/get-namespace', {'namespace': 'grafana'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hub-docker/get-namespace", {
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
	result, err := c.Run(ctx, "hub-docker/get-namespace", sandbase.Params{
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

Same call via the path form: `POST /v1/api/hub-docker/get-namespace` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `namespace` | string | yes | Docker Hub namespace: an organization or user name; `library` for Docker Official Images. Pattern: ^[a-z0-9]+(?:[._-][a-z0-9]+)*$.  |

## Details

This API retrieves public profile metadata for a Docker Hub namespace, which can represent either an organization or an individual user account. It accepts a single namespace identifier, such as an organization name, username, or 'library' for Docker Official Images.

### Use cases

- Verify whether a container image publisher is an organization or an individual account.
- Confirm publisher authenticity by checking for the verified publisher badge.
- Display organization profile information like company name, location, and external website alongside image listings.
- Inspect the creation date and activity status of an account before pulling third-party images.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hub-docker/get-namespace" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"namespace": "grafana"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `namespace` | string | Yes | Docker Hub namespace: an organization or user name; `library` for Docker Official Images. Pattern: ^[a-z0-9]+(?:[._-][a-z0-9]+)*$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "badge": "verified_publisher",
  "company": "Grafana Labs",
  "date_joined": "2014-06-14T05:02:48.831028Z",
  "full_name": "Grafana",
  "gravatar_url": "https://www.gravatar.com/avatar/31cea69afa424609b2d83621b4d47f1d?s=80&r=g&d=mm",
  "id": "75dd122074c011e4bea40242ac11001b",
  "is_active": true,
  "location": "Sweden",
  "namespace": "grafana",
  "observed_at_ms": 1798475372092,
  "profile_url": "https://grafana.com/",
  "source_url": "https://hub.docker.com/v2/orgs/grafana/",
  "type": "Organization",
  "url": "https://hub.docker.com/u/grafana",
  "uuid": "75dd1220-74c0-11e4-bea4-0242ac11001b"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `namespace` | The Docker Hub namespace handle provided in the query. |
| `type` | The account classification, such as 'Organization' or 'User'. |
| `badge` | The verification badge assigned to the namespace, such as 'verified_publisher'. |
| `company` | The registered company or organization name. |
| `full_name` | The public display name of the user or organization. |
| `location` | The geographical location declared on the profile. |
| `date_joined` | The ISO 8601 timestamp indicating when the namespace was registered on Docker Hub. |
| `is_active` | A boolean indicating whether the namespace account is active. |
| `profile_url` | The external website URL linked on the publisher profile. |
| `url` | The canonical Docker Hub profile URL for this namespace. |

### Notes

- The `namespace` parameter must match the pattern `^[a-z0-9]+(?:[._-][a-z0-9]+)*$`, such as `grafana` or `library` for official images.
- This endpoint returns details for both user accounts and organizations through the same interface.
- To retrieve the image repositories published by a namespace, use [hub-docker/list-namespace-repositories](list-namespace-repositories.md).
- Data comes from Docker Hub and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hub-docker/get-namespace.json`](../../../catalog/models/hub-docker/get-namespace.json) · Store page: https://www.sandbase.ai/model/hub-docker/get-namespace
