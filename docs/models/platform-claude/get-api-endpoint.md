# Claude Developer Platform Docs Endpoint Reference API: pricing, parameters and code examples

`platform-claude/get-api-endpoint` · data API · Claude Developer Platform docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/claude-developer-platform-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=platform-claude%2Fget-api-endpoint#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get structured documentation and parameter schemas for Claude endpoints by providing an HTTP method and route path, with an optional character limit.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=platform-claude%2Fget-api-endpoint#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=platform-claude%2Fget-api-endpoint#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "platform-claude/get-api-endpoint", "method": "GET", "path": "/v1/models/{model_id}"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('platform-claude/get-api-endpoint', {'method': 'GET', 'path': '/v1/models/{model_id}'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("platform-claude/get-api-endpoint", {
  "method": "GET",
  "path": "/v1/models/{model_id}"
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
	result, err := c.Run(ctx, "platform-claude/get-api-endpoint", sandbase.Params{
		"method": "GET",
		"path": "/v1/models/{model_id}",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/platform-claude/get-api-endpoint` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `path` | string | yes | API path with placeholders as documented, e.g. `/v1/messages` or `/v1/models/{model_id}`.  |
| `method` | string | yes | HTTP method.  |
| `max_chars` | number |  | Truncate `content` to this many characters; the whole text is returned when omitted.  |

## Details

This API returns the structured documentation and parameter schema for a specific Claude API endpoint. It requires an HTTP method and the exact documented route path, such as `/v1/models/{model_id}`. Callers can optionally provide a character limit to truncate the returned Markdown documentation.

### Use cases

- Verify required path, header, query, and body parameters before making calls to a Claude API route.
- Inspect the schema and types of returned response fields to generate client data models.
- Extract official curl commands and sample JSON responses for automated testing or internal documentation.
- Check whether specific parameters or response fields are marked as deprecated.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/platform-claude/get-api-endpoint" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"method": "GET", "path": "/v1/models/{model_id}"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Truncate `content` to this many characters; the whole text is returned when omitted. |
| `method` | string | Yes | HTTP method. |
| `path` | string | Yes | API path with placeholders as documented, e.g. `/v1/messages` or `/v1/models/{model_id}`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chars": 11293,
  "content": "# Get a Model\n\n**GET** `/v1/models/{model_id}`\n\nGet a specific model.\n\nThe Models API response can be used to determine information about a specific model or...",
  "description": "Get a specific model.\n\nThe Models API response can be used to determine information about a specific model or resolve a model alias to a model ID.",
  "example_request": "curl https://api.anthropic.com/v1/models/$MODEL_ID \\\n    -H 'anthropic-version: 2026-10-21' \\\n    -H \"Authorization: Bearer $ANTHROPIC_API_KEY\"",
  "example_response": "{\n  \"id\": \"claude-opus-5-5\",\n  \"capabilities\": {\n    \"async_tools\": {\n      \"supported\": true\n    },\n    \"batch\": {\n      \"supported\": true\n    },\n    \"citat...",
  "example_response_status": "200",
  "method": "GET",
  "observed_at_ms": 1798477978601,
  "parameters": [
    {
      "deprecated": false,
      "description": "Model identifier or alias.",
      "location": "path",
      "name": "model_id",
      "required": true,
      "type": "string"
    }
  ],
  "path": "/v1/models/{model_id}",
  "returns": {
    "fields": [
      {
        "deprecated": false,
        "description": "Object type.",
        "name": "type",
        "required": true,
        "type": "\"model\""
      }
    ],
    "type": "ModelInfo object"
  },
  "source_url": "https://platform.claude.com/docs/mcp",
  "summary": "Get a specific model.",
  "title": "Get a Model",
  "truncated": false,
  "url": "https://platform.claude.com/docs/en/api/models/retrieve"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `content` | The full reference documentation for the endpoint rendered in Markdown. |
| `truncated` | Boolean indicating whether the content field was cut short due to max_chars. |
| `parameters[].name` | The name of the request parameter. |
| `parameters[].location` | The part of the HTTP request where the parameter belongs, such as path or header. |
| `parameters[].required` | Boolean indicating whether the parameter must be supplied in the request. |
| `returns.type` | The top-level object or data type returned in a successful response. |
| `returns.fields[]` | List of top-level properties present in the response object, including their types and descriptions. |
| `example_request` | A sample curl request command configured with headers and URL parameters. |
| `example_response` | A string containing a sample JSON response payload returned by the endpoint. |

### Notes

- The path argument must use the exact route template with placeholder notation, such as `/v1/models/{model_id}`.
- Endpoints not found in the official documentation return a not_found error response.
- To look up broader guides or find endpoints by keyword, use [platform-claude/search-docs](search-docs.md) or [platform-claude/get-page](get-page.md).
- Data comes from Claude Developer Platform docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/platform-claude/get-api-endpoint.json`](../../../catalog/models/platform-claude/get-api-endpoint.json) · Store page: https://www.sandbase.ai/model/platform-claude/get-api-endpoint
