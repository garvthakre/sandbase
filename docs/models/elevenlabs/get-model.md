# ElevenLabs Model Details API: pricing, parameters and code examples

`elevenlabs/get-model` · data API · ElevenLabs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/elevenlabs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=elevenlabs%2Fget-model#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up supported languages, character limits, operational status, and documentation for an ElevenLabs model using its model ID and optional max chars.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=elevenlabs%2Fget-model#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=elevenlabs%2Fget-model#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "elevenlabs/get-model", "model_id": "eleven_multilingual_v2"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('elevenlabs/get-model', {'model_id': 'eleven_multilingual_v2'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("elevenlabs/get-model", {
  "model_id": "eleven_multilingual_v2"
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
	result, err := c.Run(ctx, "elevenlabs/get-model", sandbase.Params{
		"model_id": "eleven_multilingual_v2",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/elevenlabs/get-model` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `model_id` | string | yes | Model id, e.g. `eleven_multilingual_v2›.  |
| `max_chars` | number |  | Truncate `content›; whole section when omitted.  |

## Details

This API returns technical specifications and documentation for a single ElevenLabs model using its identifier. It requires a `model_id` parameter and optionally accepts `max_chars` to limit the length of the returned documentation text. The response includes supported languages, character constraints, operational status, and the full Markdown description from the official model reference.

### Use cases

- Check whether a specific model supports a target language code before sending synthesis requests.
- Look up input character limits and estimated maximum audio durations for request validation.
- Display model capabilities and usage considerations within an internal audio generation dashboard.
- Verify whether a model status is current or if a replacement has been designated.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/elevenlabs/get-model" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model_id": "eleven_multilingual_v2"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Truncate `content›; whole section when omitted. |
| `model_id` | string | Yes | Model id, e.g. `eleven_multilingual_v2›. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "approx_audio_duration": "~10 minutes",
  "character_limit": 10000,
  "chars": 1366,
  "content": "## Multilingual v2\n\nEleven Multilingual v2 is a previous generation emotionally-aware speech synthesis model. It produces natural, lifelike speech with high ...",
  "description": "Our lifelike model with rich emotional expression",
  "language_codes": [
    "en"
  ],
  "languages": "en, ja, zh, de, hi, fr, ko, pt, it, es, id, nl, tr, fil, pl, sv, bg, ro, ar, cs, el, fi, hr, ms, sk, da, ta, uk, ru",
  "languages_url": null,
  "latency_ms": null,
  "model_id": "eleven_multilingual_v2",
  "observed_at_ms": 1798475147215,
  "replacement": null,
  "section": {
    "anchor": "multilingual-v2",
    "text": "Multilingual v2",
    "url": "https://elevenlabs.io/docs/overview/models#multilingual-v2"
  },
  "source_url": "https://elevenlabs.io/docs/overview/models",
  "status": "current",
  "truncated": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `model_id` | Unique string identifier of the model, such as `eleven_multilingual_v2`. |
| `description` | Short summary describing the intended purpose or specialty of the model. |
| `character_limit` | Maximum number of input characters accepted in a single generation request. |
| `approx_audio_duration` | Estimated audio duration produced when generating at the full character limit. |
| `language_codes[]` | Two-letter ISO language codes directly supported by the model. |
| `languages` | Comma-separated string of all supported language codes. |
| `content` | Markdown text from the model's documentation section, or null if no section exists. |
| `status` | Lifecycle status of the model, such as `current`. |
| `section.url` | Direct URL linking to the model's documentation anchor on the official website. |
| `truncated` | Boolean indicating whether the `content` field was shortened by the `max_chars` parameter. |

### Notes

- Supplying an unknown `model_id` returns a `not_found` status.
- The `content` property will be `null` if the official reference page does not include a dedicated documentation section for the model.
- Set `max_chars` to shorten long Markdown sections; the `chars` field shows the length of the returned text.
- To discover valid model identifiers, call [elevenlabs/list-models](list-models.md).
- Data comes from ElevenLabs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/elevenlabs/get-model.json`](../../../catalog/models/elevenlabs/get-model.json) · Store page: https://www.sandbase.ai/model/elevenlabs/get-model
