# ElevenLabs Model Catalog API: pricing, parameters and code examples

`elevenlabs/list-models` · data API · ElevenLabs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/elevenlabs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=elevenlabs%2Flist-models#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List ElevenLabs models with IDs, language support, character limits, and latency metrics. Filter the catalog by keyword query or deprecation status.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=elevenlabs%2Flist-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=elevenlabs%2Flist-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "elevenlabs/list-models"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('elevenlabs/list-models', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("elevenlabs/list-models", {});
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
	result, err := c.Run(ctx, "elevenlabs/list-models", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/elevenlabs/list-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Substring of the model id or description, e.g. `flash› or `speech recognition›.  |
| `include_deprecated` | boolean |  | Include deprecated models (default true).  |

## Details

This API returns a list of ElevenLabs models documented on their official models page, detailing each model's ID, description, supported languages, character limits, expected latency, and deprecation status. It accepts optional parameters to filter by text substring or exclude deprecated models. All request parameters are optional.

### Use cases

- Select an active model identifier to pass into speech synthesis or transcription API calls.
- Verify maximum character limits and audio durations to size input batches appropriately.
- Identify deprecated models and find their designated replacement identifiers.
- Filter for low-latency models with stated response times for real-time conversational agents.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/elevenlabs/list-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_deprecated` | boolean | No | Include deprecated models (default true). |
| `q` | string | No | Substring of the model id or description, e.g. `flash› or `speech recognition›. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 27,
  "include_deprecated": true,
  "models": [
    {
      "approx_audio_duration": "~100 minutes",
      "character_limit": 100000,
      "description": "Our most emotionally rich, expressive speech synthesis model",
      "language_codes": [],
      "languages": "90+ languages",
      "languages_url": "https://elevenlabs.io/docs/overview/models#supported-languages",
      "latency_ms": null,
      "model_id": "eleven_v4",
      "replacement": null,
      "section": {
        "anchor": "eleven-v4",
        "text": "Eleven v4",
        "url": "https://elevenlabs.io/docs/overview/models#eleven-v4"
      },
      "status": "current"
    }
  ],
  "observed_at_ms": 1798475160746,
  "q": null,
  "source_url": "https://elevenlabs.io/docs/overview/models"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of models matching the query and returned in the list. |
| `models[].model_id` | The unique identifier string used to specify the model in API requests. |
| `models[].description` | A brief explanation of the model's design, primary use case, or capabilities. |
| `models[].latency_ms` | The documented latency in milliseconds, or null if no latency figure is published. |
| `models[].character_limit` | The maximum input character limit permitted for the model, or null if unspecified. |
| `models[].approx_audio_duration` | An estimate of generated audio length corresponding to the character limit, such as '~100 minutes'. |
| `models[].status` | The lifecycle status of the model, typically indicating whether it is current or deprecated. |
| `models[].replacement` | The replacement model ID recommended by the documentation if the model is deprecated, or null. |
| `models[].section.url` | The direct URL to the documentation section detailing this specific model. |

### Notes

- The parameter `include_deprecated` defaults to `true`; set it to `false` to view only active models.
- The `q` parameter matches substrings against both `model_id` and `description`.
- To retrieve individual model specifications directly, use [elevenlabs/get-model](get-model.md).
- Data comes from ElevenLabs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/elevenlabs/list-models.json`](../../../catalog/models/elevenlabs/list-models.json) · Store page: https://www.sandbase.ai/model/elevenlabs/list-models
