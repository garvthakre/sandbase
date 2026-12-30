# Vercel List REST API Endpoints API: pricing, parameters and code examples

`vercel/list-rest-api-endpoints` · data API · Vercel · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vercel.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vercel%2Flist-rest-api-endpoints#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find the Vercel REST API endpoint for a task (deployments, projects, domains, env vars), then read its parameters with `get_page` using `docs_path`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vercel%2Flist-rest-api-endpoints#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vercel%2Flist-rest-api-endpoints#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vercel/list-rest-api-endpoints"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vercel/list-rest-api-endpoints', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vercel/list-rest-api-endpoints", {});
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
	result, err := c.Run(ctx, "vercel/list-rest-api-endpoints", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vercel/list-rest-api-endpoints` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Words, e.g. `deployment events` or `env`.  |
| `group` | string |  | Group heading as listed in `groups`, e.g. `Deployments` (case-insensitive).  |
| `limit` | number |  | Results per call, 1 to 500. Defaults to 25.  |
| `method` | string |  | HTTP method: GET, POST, PATCH, PUT or drop.  |
| `offset` | number |  | Skip this many matches; pass the previous `next_offset` (also the continuation).  |

## Details

This API returns an indexed directory of Vercel REST API endpoints, including their HTTP methods, URL paths, category groups, and documentation paths. Requests can be submitted with an empty body to browse all endpoints, or narrowed using search terms, category groups, and HTTP methods. It also provides the full list of available endpoint groups and pagination metadata.

### Use cases

- Find specific Vercel REST API endpoints related to deployments, domains, projects, or environment variables.
- List all available endpoints under a specific category group like Perimeters or Access Groups.
- Filter endpoints by HTTP method to identify read-only or state-modifying actions.
- Obtain documentation file paths to look up full endpoint parameter specifications in downstream requests.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vercel/list-rest-api-endpoints" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `group` | string | No | Group heading as listed in `groups`, e.g. `Deployments` (case-insensitive). |
| `limit` | number | No | Results per call, 1 to 500. Defaults to 25. |
| `method` | string | No | HTTP method: GET, POST, PATCH, PUT or drop. |
| `offset` | number | No | Skip this many matches; pass the previous `next_offset` (also the continuation). |
| `q` | string | No | Words, e.g. `deployment events` or `env`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "endpoints": [
    {
      "docs_path": "docs/rest-api/perimeters/list-perimeters",
      "docs_url": "https://vercel.com/docs/rest-api/perimeters/list-perimeters",
      "group": "Perimeters",
      "markdown_url": "https://vercel.com/docs/rest-api/perimeters/list-perimeters.md",
      "method": "GET",
      "path": "/v1/perimeters",
      "summary": "List perimeters"
    }
  ],
  "groups": [
    "Perimeters"
  ],
  "listed_count": 532,
  "next_offset": 25,
  "observed_at_ms": 1798475372361,
  "query": {
    "group": null,
    "limit": 25,
    "method": null,
    "offset": 0,
    "q": null
  },
  "source_url": "https://vercel.com/docs/rest-api.md",
  "total_count": 532
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of endpoint entries included in the current response page. |
| `endpoints[].path` | URL route path for the endpoint, including parameterized path segments. |
| `endpoints[].method` | HTTP method accepted by the endpoint, such as GET, POST, or PATCH. |
| `endpoints[].summary` | Brief summary of the operation performed by the endpoint. |
| `endpoints[].group` | Functional category grouping the endpoint belongs to. |
| `endpoints[].docs_path` | Relative documentation path for the endpoint specification. |
| `groups[]` | Complete list of available category groups across all Vercel REST API endpoints. |
| `next_offset` | Integer offset to supply in subsequent requests to retrieve the next page of results. |
| `total_count` | Total number of endpoints matching the applied filter criteria. |

### Notes

- Pagination is controlled by `offset` and `limit`, with `limit` supporting integer values from 1 to 500 (defaults to 25).
- Use the returned `docs_path` with [vercel/get-page](get-page.md) to view request parameters, headers, and payload schemas for an endpoint.
- The `group` parameter is case-insensitive and accepts any category listed in the `groups` array.
- Data comes from Vercel and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vercel/list-rest-api-endpoints.json`](../../../catalog/models/vercel/list-rest-api-endpoints.json) · Store page: https://www.sandbase.ai/model/vercel/list-rest-api-endpoints
