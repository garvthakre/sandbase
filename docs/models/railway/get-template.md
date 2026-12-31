# Railway Template Details API: pricing, parameters and code examples

`railway/get-template` · data API · Railway · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/railway.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=railway%2Fget-template#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To see what a Railway template deploys and what it needs before deploying it, or to get the exact `railway deploy --template` command.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=railway%2Fget-template#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=railway%2Fget-template#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "railway/get-template", "code": "postgres"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('railway/get-template', {'code': 'postgres'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("railway/get-template", {
  "code": "postgres"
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
	result, err := c.Run(ctx, "railway/get-template", sandbase.Params{
		"code": "postgres",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/railway/get-template` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a template URL, e.g. https://railway.com/deploy/postgres. Pattern: ^https?://.  |
| `code` | string |  | Template code, e.g. `postgres`.  |

## Details

This API returns the configuration and deployment metadata for a single Railway template, including service image sources, volume mounts, environment variables, and deploy commands. It requires either a template `code` or a full railway.com/deploy URL. If the specified template does not exist, the API returns a not_found error.

### Use cases

- Inspect required environment variables and secrets before running a template deployment.
- Retrieve the exact CLI deploy command to automate infrastructure setup in scripts.
- Verify container images, networking configurations, and volume mount paths for template services.
- Check template health scores and active deployment counts to assess reliability.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/railway/get-template" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code": "postgres"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code` | string | No | Template code, e.g. `postgres`. |
| `url` | string | No | Alternatively a template URL, e.g. https://railway.com/deploy/postgres. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "active_deploys": 284841,
  "category": "Storage",
  "code": "postgres",
  "creator": "Railway Templates",
  "deploy": {
    "cli": "railway deploy --template postgres",
    "mcp_args": null,
    "mcp_server": null,
    "mcp_tool": null
  },
  "deploys": 404603,
  "description": "PostgreSQL database with pgvector, PostGIS, pg_cron, pgmq and pgaudit included",
  "expected_services": 1,
  "generated_at": null,
  "health": 100,
  "id": "b55da7dc-09be-4140-bc65-1284d15d349c",
  "inputs": [
    {
      "default": "postgresql://${{PGUSER}}:${{POSTGRES_PASSWORD}}@${{RAILWAY_PRIVATE_DOMAIN}}:5432/${{PGDATABASE}}",
      "description": "URL to connect to Postgres database.",
      "generate": null,
      "key": "DATABASE_URL",
      "optional": false,
      "railway_source": "PGUSER",
      "secret": false,
      "service": "Postgres",
      "strategy": "railway_provided"
    }
  ],
  "manifest_url": null,
  "name": "PostgreSQL",
  "needs_volume": true,
  "observed_at_ms": 1798478076259,
  "services": [
    {
      "http": false,
      "image": "ghcr.io/railwayapp-templates/postgres-ssl:18",
      "name": "Postgres",
      "needs_volume": true,
      "repo": null,
      "tcp_ports": [],
      "volume_mount_path": "/var/lib/postgresql/data"
    }
  ],
  "source_url": "https://backboard.railway.com/graphql/v2",
  "status": "verified",
  "success_rate_30d": null,
  "url": "https://railway.com/deploy/postgres",
  "validated_at": null,
  "validation": null,
  "verified": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code` | Short slug identifier for the template. |
| `deploy.cli` | Shell command used to trigger deployment through the Railway CLI. |
| `health` | Integer health score indicating deployment reliability on a scale up to 100. |
| `active_deploys` | Count of running deployments currently instantiated from this template. |
| `inputs[].key` | Environment variable name defined by the template. |
| `inputs[].strategy` | Assignment method for the variable, such as default, railway_provided, or secret generation. |
| `services[].image` | Container image URI deployed for the service, or null if built from source. |
| `services[].volume_mount_path` | Directory path where persistent storage is mounted within the container. |

### Notes

- Provide either `code` (e.g., `postgres`) or `url` (e.g., `https://railway.com/deploy/postgres`) in the request.
- Requests for missing or invalid template identifiers return a `not_found` error response.
- To find valid template codes to query, use [railway/search-templates](search-templates.md) or [railway/list-category-templates](list-category-templates.md).
- Data comes from Railway and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/railway/get-template.json`](../../../catalog/models/railway/get-template.json) · Store page: https://www.sandbase.ai/model/railway/get-template
