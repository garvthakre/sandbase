# OVHcloud List API Models API: pricing, parameters and code examples

`ovhcloud/list-api-models` · data API · OVHcloud · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ovhcloud.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ovhcloud%2Flist-api-models#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Inspecting OVHcloud API object schemas, field counts, and enum types.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ovhcloud%2Flist-api-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ovhcloud%2Flist-api-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ovhcloud/list-api-models"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ovhcloud/list-api-models', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ovhcloud/list-api-models", {});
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
	result, err := c.Run(ctx, "ovhcloud/list-api-models", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ovhcloud/list-api-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum models to return (default 20).  |
| `query` | string |  | Optional filter on model id or description.  |
| `service` | string |  | OVHcloud API service schema (default cloud).  |

## Details

This API lists and searches data models and enumerations from official OVHcloud API schemas such as cloud, vps, or dedicated/server. It returns model metadata including identifier, type classification, description, and counts of fields or enum values. All request parameters are optional, with defaults provided for the service and result limit.

### Use cases

- Find the available values and allowed types for specific API enums like project access or ACL types.
- Check whether a schema definition is classified as an object or an enum before parsing payloads.
- Inspect the field count and description of complex response objects used in cloud endpoints.
- Search for relevant models across services using text queries to assist in client SDK generation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ovhcloud/list-api-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum models to return (default 20). |
| `query` | string | No | Optional filter on model id or description. |
| `service` | string | No | OVHcloud API service schema (default cloud). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "matched": 836,
  "models": [
    {
      "description": "Possible values for project access type",
      "enum_values_count": 2,
      "fields_count": 0,
      "id": "cloud.AccessTypeEnum",
      "kind": "enum"
    }
  ],
  "returned": 20,
  "service": "cloud",
  "total_models": 836,
  "url": "https://eu.api.ovh.com/v1/cloud.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `service` | The name of the queried OVHcloud API schema service, such as 'cloud'. |
| `total_models` | The total number of models defined within the target service schema. |
| `matched` | The number of models that match the filter criteria or query string. |
| `returned` | The number of model records returned in the current response array. |
| `url` | The direct URL to the source JSON schema file used for the query. |
| `models[].id` | The unique identifier of the model or enum, structured as dot-separated namespaces. |
| `models[].kind` | The type of schema definition, indicating either 'enum' or 'object'. |
| `models[].description` | A short summary explaining the purpose of the model or enum. |
| `models[].enum_values_count` | The total number of permitted enum values, which is 0 for object models. |
| `models[].fields_count` | The total number of properties defined on the model, which is 0 for enum types. |

### Notes

- The default service schema is 'cloud', but other schemas such as 'vps' or 'dedicated/server' can be specified.
- Results are capped at 20 models by default unless overridden by the 'limit' parameter.
- The 'query' parameter performs a case-insensitive substring search against the model's id and description fields.
- To browse the corresponding HTTP routes and methods, use [ovhcloud/list-api-endpoints](list-api-endpoints.md).
- Data comes from OVHcloud and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ovhcloud/list-api-models.json`](../../../catalog/models/ovhcloud/list-api-models.json) · Store page: https://www.sandbase.ai/model/ovhcloud/list-api-models
