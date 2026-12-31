# OpenCode Docs & Config Schema JSON Specification API: pricing, parameters and code examples

`opencode/get-config-schema` · data API · OpenCode Docs & Config Schema · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/opencode-docs-config-schema.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=opencode%2Fget-config-schema#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking valid keys, types, and descriptions for opencode.jsonc configuration files.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=opencode%2Fget-config-schema#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=opencode%2Fget-config-schema#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "opencode/get-config-schema"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('opencode/get-config-schema', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("opencode/get-config-schema", {});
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
	result, err := c.Run(ctx, "opencode/get-config-schema", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/opencode/get-config-schema` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Optional case-insensitive filter on property name or description.  |

## Details

This API retrieves the current OpenCode JSON configuration schema for opencode.jsonc files, listing top-level configuration keys along with their types and descriptions. It accepts an optional case-insensitive search string to filter properties by name or description. You can pass an empty request body to retrieve all top-level schema properties.

### Use cases

- Validating property names and expected data types before saving an opencode.jsonc configuration file.
- Building auto-completion or linting tools for OpenCode configuration settings in text editors.
- Searching for specific agent-related or tool-related configuration options by keyword.
- Auditing configuration settings against the schema to detect deprecated or unsupported keys.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/opencode/get-config-schema" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Optional case-insensitive filter on property name or description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "properties": [
    {
      "description": "JSON schema reference for configuration validation",
      "name": "$schema",
      "value_type": "string"
    }
  ],
  "schema_id": "https://opencode.ai/config.json",
  "source_url": "https://opencode.ai/config.json",
  "total_properties": 51
}
```

### Response fields

| Field | Meaning |
|---|---|
| `properties[]` | Array of top-level configuration property objects matching the query. |
| `properties[].name` | Name of the configuration property key, such as '$schema' or 'agent'. |
| `properties[].value_type` | Expected data type for the configuration property, such as 'string' or 'object'. |
| `properties[].description` | Human-readable explanation of what the configuration property controls, occasionally including reference documentation URLs. |
| `schema_id` | URI identifier defining the JSON schema version and location. |
| `source_url` | Direct URL pointing to the raw remote JSON configuration schema file. |
| `total_properties` | Total count of properties defined in the configuration schema. |

### Notes

- The optional `query` parameter performs a case-insensitive search across both the `name` and `description` fields.
- Leaving the request body empty returns the complete list of all top-level configuration properties.
- To read the complete reference documentation for specific features referenced in descriptions, use [opencode/get-doc](get-doc.md).
- Data comes from OpenCode Docs & Config Schema and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/opencode/get-config-schema.json`](../../../catalog/models/opencode/get-config-schema.json) · Store page: https://www.sandbase.ai/model/opencode/get-config-schema
