# Railway Search Templates API: pricing, parameters and code examples

`railway/search-templates` · data API · Railway · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/railway.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=railway%2Fsearch-templates#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find a template that deploys a given piece of software on Railway (Postgres, n8n, Redis, Ghost, Strapi).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=railway%2Fsearch-templates#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=railway%2Fsearch-templates#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "railway/search-templates"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('railway/search-templates', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("railway/search-templates", {});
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
	result, err := c.Run(ctx, "railway/search-templates", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/railway/search-templates` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Words to match, e.g. `postgres` or `n8n worker`.  |
| `limit` | number |  | Maximum records, 1-200. Defaults to 25.  |
| `offset` | number |  | Records to skip; pass the previous call's continuation. Defaults to 0.  |
| `status` | string |  | Keep only `verified` or `unverified` templates (Railway's verified badge); `validated` is read as `verified`. Railway no longer posts validation health, so `degraded` and `unvalidated` are refused: pass `verified`…  |
| `verified` | boolean |  | Keep only templates with (true) or without (false) Railway's verified badge.  |

## Details

This API searches and lists one-click deployment templates available on Railway. It accepts optional search terms, verification filters, and pagination offsets. Results include template names, unique code slugs, author details, active deployment counts, and web deployment URLs.

### Use cases

- Find deployment templates for specific software such as PostgreSQL, Redis, or n8n.
- List the most popular community templates sorted by active deployment volume.
- Filter templates to return only configurations verified by Railway.
- Retrieve template code slugs to query detailed service architectures.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/railway/search-templates" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum records, 1-200. Defaults to 25. |
| `offset` | number | No | Records to skip; pass the previous call's continuation. Defaults to 0. |
| `q` | string | No | Words to match, e.g. `postgres` or `n8n worker`. |
| `status` | string | No | Keep only `verified` or `unverified` templates (Railway's verified badge); `validated` is read as `verified`. Railway no longer posts validation health, so `degraded` and `unvalidated` are refused: pass `verified` instead. |
| `verified` | boolean | No | Keep only templates with (true) or without (false) Railway's verified badge. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "observed_at_ms": 1798475325175,
  "offset": 0,
  "query": null,
  "source_url": "https://backboard.railway.com/graphql/v2",
  "status": null,
  "templates": [
    {
      "active_deploys": 284838,
      "code": "postgres",
      "creator": "Railway Templates",
      "description": "PostgreSQL database with pgvector, PostGIS, pg_cron, pgmq and pgaudit included",
      "health": 100,
      "manifest_url": null,
      "name": "PostgreSQL",
      "status": "verified",
      "url": "https://railway.com/deploy/postgres",
      "verified": true
    }
  ],
  "total": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of template records returned in the current page. |
| `offset` | Number of records skipped from the beginning of the search results. |
| `templates[].code` | Unique slug identifier for the template. |
| `templates[].name` | Human-readable display title of the template. |
| `templates[].description` | Short summary explaining what the template provisions and configures. |
| `templates[].creator` | Username or entity name of the author who published the template. |
| `templates[].active_deploys` | Current count of active deployments running this template. |
| `templates[].health` | Template reliability score, typically represented out of 100. |
| `templates[].verified` | True if the template has been vetted and granted Railway's verified badge. |
| `templates[].url` | Direct URL to deploy the template in the Railway web interface. |

### Notes

- When `q` is omitted, the API lists templates sorted by Railway's default popularity order.
- Pagination is handled using `limit` (integer from 1 to 200, defaulting to 25) and `offset`.
- Filter results to official configurations by setting `verified` to true or `status` to "verified".
- Pass a template's `code` into [railway/get-template](get-template.md) to inspect its full manifest, environment variables, and services.
- Data comes from Railway and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/railway/search-templates.json`](../../../catalog/models/railway/search-templates.json) · Store page: https://www.sandbase.ai/model/railway/search-templates
