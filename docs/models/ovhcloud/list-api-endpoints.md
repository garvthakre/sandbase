# OVHcloud List API Endpoints API: pricing, parameters and code examples

`ovhcloud/list-api-endpoints` · data API · OVHcloud · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ovhcloud.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ovhcloud%2Flist-api-endpoints#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering OVHcloud API paths, HTTP methods, response types, and lifecycle status.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ovhcloud%2Flist-api-endpoints#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ovhcloud%2Flist-api-endpoints#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ovhcloud/list-api-endpoints"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ovhcloud/list-api-endpoints', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ovhcloud/list-api-endpoints", {});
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
	result, err := c.Run(ctx, "ovhcloud/list-api-endpoints", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ovhcloud/list-api-endpoints` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum endpoints to return (default 20).  |
| `query` | string |  | Optional filter on endpoint path or description.  |
| `method` | string |  | Optional HTTP method filter.  |
| `service` | string |  | OVHcloud API service schema (default cloud).  |

## Details

This API returns a list of OVHcloud REST API endpoints, providing their HTTP methods, URL paths, parameter counts, response types, and lifecycle statuses. It accepts optional parameters to filter by service schema, HTTP method, text query, and maximum results returned.

### Use cases

- Identify which OVHcloud endpoints are in beta or production lifecycle status.
- Search for valid URL paths and HTTP methods when building custom OVHcloud API integrations.
- Determine the response data model associated with a specific endpoint route.
- Filter endpoints by keyword to discover operations related to orders, billing, or cloud instances.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ovhcloud/list-api-endpoints" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum endpoints to return (default 20). |
| `method` | string | No | Optional HTTP method filter. |
| `query` | string | No | Optional filter on endpoint path or description. |
| `service` | string | No | OVHcloud API service schema (default cloud). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_version": "1.0",
  "endpoints": [
    {
      "api_status": "BETA",
      "description": "Get agreements related to a product",
      "method": "GET",
      "parameters_count": 1,
      "path": "/cloud/agreements",
      "response_type": "cloud.project.ProductAgreements"
    }
  ],
  "matched": 976,
  "returned": 20,
  "service": "cloud",
  "total_endpoints": 976,
  "url": "https://eu.api.ovh.com/v1/cloud.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `endpoints[].path` | The URL route for the API endpoint. |
| `endpoints[].method` | The HTTP method used to access the endpoint, such as GET. |
| `endpoints[].api_status` | The lifecycle stability status of the endpoint, such as BETA or PRODUCTION. |
| `endpoints[].description` | A brief explanation of the endpoint's purpose. |
| `endpoints[].parameters_count` | The total number of input parameters accepted by the endpoint. |
| `endpoints[].response_type` | The data type or schema model name returned by the endpoint. |
| `matched` | The total number of endpoints that matched the query criteria. |
| `returned` | The number of endpoint records included in the current response. |
| `service` | The name of the queried OVHcloud schema service. |

### Notes

- By default, the API queries the "cloud" schema and returns up to 20 endpoints.
- Use the `service` parameter to switch between different OVHcloud service schemas, such as cloud or vps.
- To look up the definitions of data structures referenced in `response_type`, use [ovhcloud/list-api-models](list-api-models.md).
- Data comes from OVHcloud and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ovhcloud/list-api-endpoints.json`](../../../catalog/models/ovhcloud/list-api-endpoints.json) · Store page: https://www.sandbase.ai/model/ovhcloud/list-api-endpoints
