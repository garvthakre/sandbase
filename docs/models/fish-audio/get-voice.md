# Fish Audio Voice Details API: pricing, parameters and code examples

`fish-audio/get-voice` · data API · Fish Audio · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fish-audio.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fish-audio%2Fget-voice#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Inspecting details and sample clips of a specific Fish Audio TTS voice model.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fish-audio%2Fget-voice#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fish-audio%2Fget-voice#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fish-audio/get-voice", "id": "90e65eaaf50e4470b8e6d43ee6afd7d5"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fish-audio/get-voice', {'id': '90e65eaaf50e4470b8e6d43ee6afd7d5'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fish-audio/get-voice", {
  "id": "90e65eaaf50e4470b8e6d43ee6afd7d5"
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
	result, err := c.Run(ctx, "fish-audio/get-voice", sandbase.Params{
		"id": "90e65eaaf50e4470b8e6d43ee6afd7d5",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fish-audio/get-voice` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | Fish Audio model hex ID (e.g. '90e65eaaf50e4470b8e6d43ee6afd7d5').  |
| `url` | string |  | Full fish.audio/m/{id} URL.  |

## Details

The Fish Audio Get Voice API returns detailed metadata, audio samples, supported languages, and usage metrics for a specific Fish Audio voice model. It requires either the model's hexadecimal identifier or its full fish.audio/m/{id} URL as input.

### Use cases

- Verify the training state and supported languages of a model before sending text-to-speech jobs.
- Retrieve sample MP3 preview links and transcriptions to display in an audio selection interface.
- Inspect community popularity metrics such as total task runs and like counts for specific voices.
- Fetch voice descriptive tags and creator attribution for cataloging voice assets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fish-audio/get-voice" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "90e65eaaf50e4470b8e6d43ee6afd7d5"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | No | Fish Audio model hex ID (e.g. '90e65eaaf50e4470b8e6d43ee6afd7d5'). |
| `url` | string | No | Full fish.audio/m/{id} URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "author": "Club RM Studios Latinoamérica",
  "created_at": "2025-07-11T02:00:27.005000Z",
  "description": "A powerful and authoritative middle-aged male voice with a dramatic, cinematic quality. It features a deep, resonant tone perfectly suited for gaming announc...",
  "id": "90e65eaaf50e4470b8e6d43ee6afd7d5",
  "languages": [
    "en"
  ],
  "like_count": 35173,
  "samples": [
    {
      "audio": "https://platform.r2.fish.audio/task/265105e4556b4c0f906b0f426de988da.mp3",
      "text": "Choose your fighter! Mario! Link! Samus! Battle mode: Team Smash! Three stock match! Ready... GO! Player One... DEFEATED! Player Two... WINS! Game Set! This ...",
      "title": "Default Sample"
    }
  ],
  "state": "trained",
  "tags": [
    "male"
  ],
  "task_count": 22405987,
  "title": "Super Smash Bros. 4/Ultimate Announcer",
  "url": "https://api.fish.audio/model/90e65eaaf50e4470b8e6d43ee6afd7d5",
  "voice_type": "tts",
  "voice_url": "https://fish.audio/m/90e65eaaf50e4470b8e6d43ee6afd7d5/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique hexadecimal identifier of the voice model. |
| `title` | The display name of the voice model. |
| `author` | The creator or studio name associated with the model. |
| `created_at` | The creation timestamp in ISO 8601 UTC format. |
| `languages[]` | Language codes supported by the voice model, such as 'en'. |
| `state` | The current training or operational state of the model, such as 'trained'. |
| `tags[]` | Descriptive category labels assigned to the voice, such as gender or character type. |
| `like_count` | The total number of user likes received by the model. |
| `task_count` | The total count of text-to-speech generation tasks run using this voice model. |
| `samples[].audio` | Direct URL to an MP3 audio file demonstrating the voice. |

### Notes

- Requests accept either the model hex ID string in 'id' or the web page address in 'url'.
- Audio preview files inside 'samples' are delivered as direct public MP3 URLs.
- To discover available voice identifiers and search across categories, use [fish-audio/search-voices](search-voices.md).
- Data comes from Fish Audio and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fish-audio/get-voice.json`](../../../catalog/models/fish-audio/get-voice.json) · Store page: https://www.sandbase.ai/model/fish-audio/get-voice
