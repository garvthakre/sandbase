# OpenAI developer docs Get Api Endpoint API: pricing, parameters and code examples

`developers-openai/get-api-endpoint` · data API · OpenAI developer docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openai-developer-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=developers-openai%2Fget-api-endpoint#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To look up the parameters and response schema of an OpenAI API endpoint.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=developers-openai%2Fget-api-endpoint#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=developers-openai%2Fget-api-endpoint#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "developers-openai/get-api-endpoint", "endpoint": "GET /v1/models"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('developers-openai/get-api-endpoint', {'endpoint': 'GET /v1/models'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("developers-openai/get-api-endpoint", {
  "endpoint": "GET /v1/models"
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
	result, err := c.Run(ctx, "developers-openai/get-api-endpoint", sandbase.Params{
		"endpoint": "GET /v1/models",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/developers-openai/get-api-endpoint` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively an API reference method page URL, e.g. https://developers.openai.com/api/reference/resources/responses/methods/make. Pattern: ^https?://.  |
| `endpoint` | string |  | HTTP method and API path, e.g. POST /v1/responses, GET /v1/models/{model}, drop https://api.openai.com/v1/files/{file_id}.  |
| `include_examples` | boolean |  | Include request and response examples (each capped at 4000 characters). Default false.  |

## Details

This API returns the schema and reference documentation for a single OpenAI API endpoint, including its parameters, return types, and descriptions. It accepts either an HTTP method and path string or a direct documentation reference URL. You can optionally request code and payload examples alongside the schema.

### Use cases

- Inspect query, header, and body parameters when generating API client libraries.
- Validate expected response fields and data types before integrating a new endpoint.
- Display endpoint descriptions and parameter requirements inside internal developer tools.
- Map required and optional request fields dynamically for automated testing workflows.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/developers-openai/get-api-endpoint" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"endpoint": "GET /v1/models"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `endpoint` | string | No | HTTP method and API path, e.g. POST /v1/responses, GET /v1/models/{model}, drop https://api.openai.com/v1/files/{file_id}. |
| `include_examples` | boolean | No | Include request and response examples (each capped at 4000 characters). Default false. |
| `url` | string | No | Alternatively an API reference method page URL, e.g. https://developers.openai.com/api/reference/resources/responses/methods/make. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://api.openai.com/v1/models",
  "description": "Lists the models available to your organization.",
  "endpoint": "GET /v1/models",
  "example_count": 1,
  "examples": null,
  "markdown_url": "https://developers.openai.com/api/reference/resources/models/methods/list.md",
  "method": "GET",
  "observed_at_ms": 1798477891590,
  "parameters": [
    {
      "description": "Pass the previous page's last_id to continue when has_more is true. Each request uses the current catalog and permissions. If the model is no longer visible,...",
      "location": "query",
      "name": "after",
      "nullable": false,
      "required": false,
      "type": "string"
    }
  ],
  "path": "/models",
  "reference_url": "https://developers.openai.com/api/reference/resources/models/methods/list",
  "returns": {
    "description": null,
    "fields": [
      {
        "description": "The model identifier, which can be referenced in the API endpoints.",
        "name": "id",
        "nullable": false,
        "required": true,
        "type": "string"
      }
    ],
    "type": "data: array of Model"
  },
  "title": "List models"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `api_url` | The full target HTTP URL of the documented API endpoint. |
| `description` | A summary explaining the purpose and behavior of the endpoint. |
| `endpoint` | The HTTP method and path identifier used to request the endpoint. |
| `parameters[].name` | The name of the request parameter. |
| `parameters[].location` | Where the parameter is placed, such as query, path, header, or body. |
| `parameters[].required` | Boolean indicating whether the request parameter is mandatory. |
| `parameters[].type` | The expected data type and any default values for the parameter. |
| `returns.type` | The top-level structure and data type of the response payload. |
| `returns.fields[].name` | The key name of a field present in the response object. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when this documentation entry was observed. |

### Notes

- Provide the endpoint as an HTTP method and path without the domain prefix (for example, `POST /v1/responses` or `GET /v1/models/{model}`), or supply a direct `developers.openai.com` reference URL.
- Set `include_examples` to `true` to return code and response samples; each sample is capped at 4,000 characters, and leaving it `false` returns `null` for the `examples` field.
- Non-existent or unrecognized paths return a not-found status.
- To search the broader developer documentation for topics or guides, use [developers-openai/search-docs](search-docs.md).
- Data comes from OpenAI developer docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/developers-openai/get-api-endpoint.json`](../../../catalog/models/developers-openai/get-api-endpoint.json) · Store page: https://www.sandbase.ai/model/developers-openai/get-api-endpoint
