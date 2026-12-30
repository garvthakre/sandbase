# Higgsfield API Docs List Endpoints API: pricing, parameters and code examples

`docs-higgsfield/list-endpoints` · data API · Higgsfield API Docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/higgsfield-api-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=docs-higgsfield%2Flist-endpoints#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For the shared API reference (request status, cancel) and a machine-readable view of the documented operations.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=docs-higgsfield%2Flist-endpoints#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=docs-higgsfield%2Flist-endpoints#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "docs-higgsfield/list-endpoints"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('docs-higgsfield/list-endpoints', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("docs-higgsfield/list-endpoints", {});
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
	result, err := c.Run(ctx, "docs-higgsfield/list-endpoints", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/docs-higgsfield/list-endpoints` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Case-insensitive text matched against path, summary and description.  |
| `tag` | string |  | Exact tag, case-insensitive, e.g. Requests.  |
| `url` | string |  | The specification URL, https://docs.higgsfield.ai/docs/openapi.json. Pattern: ^https?://.  |

## Details

This API returns operation definitions parsed from Higgsfield's published OpenAPI specification, including paths, HTTP methods, operation IDs, and response codes. Users can submit an empty request to fetch all documented operations or pass query parameters to filter results. It also supplies specification metadata such as server URLs, API title, and version.

### Use cases

- Discover standard platform operations like checking request status or canceling generation jobs.
- Filter endpoints by category tags such as Soul or Kling Video.
- Inspect HTTP methods, paths, and operation IDs to scaffold API client libraries.
- Verify the active server base URLs and current OpenAPI specification version.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/docs-higgsfield/list-endpoints" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `q` | string | No | Case-insensitive text matched against path, summary and description. |
| `tag` | string | No | Exact tag, case-insensitive, e.g. Requests. |
| `url` | string | No | The specification URL, https://docs.higgsfield.ai/docs/openapi.json. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 9,
  "endpoints": [
    {
      "description": "Submit an asynchronous generation request to `/higgsfield-ai/soul/standard`. The response includes request metadata for status tracking and cancellation.",
      "has_request_body": true,
      "method": "POST",
      "operation_id": "post_higgsfield_ai_soul_standard",
      "parameters": [],
      "path": "/higgsfield-ai/soul/standard",
      "responses": [
        "200"
      ],
      "summary": "Create higgsfield-ai soul standard",
      "tags": [
        "Soul"
      ]
    }
  ],
  "observed_at_ms": 1798475329730,
  "q": null,
  "servers": [
    "https://api.higgsfield.ai"
  ],
  "source_url": "https://docs.higgsfield.ai/docs/openapi.json",
  "tag": null,
  "title": "Higgsfield API",
  "total": 9,
  "version": "2.0.0"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of endpoints returned in the current response. |
| `total` | The total number of endpoints matching the search criteria. |
| `endpoints[].path` | The relative URL path for the operation. |
| `endpoints[].method` | The HTTP request method for the endpoint, such as POST. |
| `endpoints[].operation_id` | The unique operation identifier assigned in the OpenAPI specification. |
| `endpoints[].has_request_body` | A boolean indicating whether the endpoint accepts an HTTP request body. |
| `endpoints[].responses[]` | A list of expected HTTP status code strings returned by the endpoint, such as "200". |
| `servers[]` | A list of base server URLs hosting the API. |
| `observed_at_ms` | The timestamp in epoch milliseconds when the specification was observed. |

### Notes

- The q parameter runs a case-insensitive search across each endpoint's path, summary, and description fields.
- The tag parameter filters endpoints by exact, case-insensitive tag names.
- This endpoint lists shared request status and cancellation routes; for full input schemas of specific generation models, use [docs-higgsfield/get-model](get-model.md).
- Data comes from Higgsfield API Docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/docs-higgsfield/list-endpoints.json`](../../../catalog/models/docs-higgsfield/list-endpoints.json) · Store page: https://www.sandbase.ai/model/docs-higgsfield/list-endpoints
