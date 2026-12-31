# ElevenLabs Endpoint Reference API: pricing, parameters and code examples

`elevenlabs/get-api-endpoint` · data API · ElevenLabs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/elevenlabs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=elevenlabs%2Fget-api-endpoint#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get parameter schemas, request body examples, responses, and server URLs for ElevenLabs endpoints using an endpoint documentation path or URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=elevenlabs%2Fget-api-endpoint#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=elevenlabs%2Fget-api-endpoint#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "elevenlabs/get-api-endpoint", "path": "api-reference/text-to-speech/convert"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('elevenlabs/get-api-endpoint', {'path': 'api-reference/text-to-speech/convert'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("elevenlabs/get-api-endpoint", {
  "path": "api-reference/text-to-speech/convert"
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
	result, err := c.Run(ctx, "elevenlabs/get-api-endpoint", sandbase.Params{
		"path": "api-reference/text-to-speech/convert",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/elevenlabs/get-api-endpoint` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively the reference URL, e.g. https://elevenlabs.io/docs/api-reference/text-to-speech/convert. Pattern: ^https?://.  |
| `path` | string |  | API reference docs path, e.g. `api-reference/text-to-speech/convert` (from search_docs or list_pages).  |

## Details

This API retrieves parsed documentation specifications for a specific ElevenLabs API endpoint using either its documentation path or full URL. It returns technical details including HTTP methods, parameter schemas, request body examples, regional server URLs, and expected responses. If the provided reference page is not an endpoint specification, the endpoint returns a not found status.

### Use cases

- Verify required query and path parameters before constructing requests to an ElevenLabs audio endpoint.
- Retrieve regional base URLs such as US or EU residency endpoints for compliance routing.
- Inspect sample JSON payloads and schema definitions for automated SDK or client generation.
- Check error status codes and description models associated with specific ElevenLabs API operations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/elevenlabs/get-api-endpoint" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "api-reference/text-to-speech/convert"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | No | API reference docs path, e.g. `api-reference/text-to-speech/convert` (from search_docs or list_pages). |
| `url` | string | No | Alternatively the reference URL, e.g. https://elevenlabs.io/docs/api-reference/text-to-speech/convert. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_path": "/v1/text-to-speech/{voice_id}",
  "body_type": "Body_text_to_speech_full",
  "content_type": "application/json",
  "description": "Converts text into speech using a voice of your choice and returns audio.",
  "endpoint": "https://api.elevenlabs.io/v1/text-to-speech/{voice_id}",
  "errors": [
    {
      "description": "Validation Error",
      "name": "Unprocessable Entity Error",
      "status": "422"
    }
  ],
  "example_request": "{\n  \"text\": \"The first move is what sets everything in motion.\",\n  \"model_id\": \"eleven_multilingual_v2\"\n}",
  "kind": "http",
  "markdown_url": "https://elevenlabs.io/docs/api-reference/text-to-speech/convert.md",
  "method": "POST",
  "observed_at_ms": 1798477902982,
  "parameters": [
    {
      "allowed_values": null,
      "default": null,
      "deprecated": false,
      "description": "ID of the voice to be used. Use the [Get voices](/docs/api-reference/voices/search) endpoint list all the available voices.",
      "location": "path",
      "name": "voice_id",
      "nullable": false,
      "required": true,
      "type": "string"
    }
  ],
  "path": "api-reference/text-to-speech/convert",
  "responses": [
    {
      "description": "The generated audio file",
      "fields": [],
      "status": "200"
    }
  ],
  "servers": [
    {
      "label": "Production, default",
      "url": "https://api.elevenlabs.io"
    }
  ],
  "title": "Create speech",
  "url": "https://elevenlabs.io/docs/api-reference/text-to-speech/convert"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `endpoint` | The full HTTP URL template for the endpoint, including any path parameter placeholders. |
| `method` | The HTTP request method used for the endpoint, such as POST or GET. |
| `kind` | The protocol type of the endpoint, such as 'http' or 'websocket'. |
| `parameters[].location` | Where the parameter is passed in the request, such as 'path', 'query', or 'header'. |
| `parameters[].required` | Boolean flag indicating whether the parameter must be included in the request. |
| `parameters[].deprecated` | Boolean flag indicating whether the parameter is deprecated. |
| `servers[].url` | The base URL for a regional server environment, such as default, US, or EU. |
| `responses[].status` | The HTTP response status code string returned by the endpoint. |
| `observed_at_ms` | Timestamp in milliseconds when this endpoint documentation was captured. |

### Notes

- Provide either `path` (relative docs path) or `url` (full URL starting with http:// or https://); documentation paths can be found using [elevenlabs/search-docs](search-docs.md) or [elevenlabs/list-pages](list-pages.md).
- WebSocket endpoints return `kind` set to 'websocket' and only specify the method and path attributes.
- Requests pointing to documentation pages that do not describe an API endpoint return a `not_found` result.
- Data comes from ElevenLabs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/elevenlabs/get-api-endpoint.json`](../../../catalog/models/elevenlabs/get-api-endpoint.json) · Store page: https://www.sandbase.ai/model/elevenlabs/get-api-endpoint
