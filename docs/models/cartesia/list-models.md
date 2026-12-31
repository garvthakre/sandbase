# Cartesia Model Catalog API: pricing, parameters and code examples

`cartesia/list-models` · data API · Cartesia · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cartesia.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cartesia%2Flist-models#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking current Cartesia TTS (Sonic) and STT (Ink) model IDs, dated snapshots, supported languages, and release status.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cartesia%2Flist-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cartesia%2Flist-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cartesia/list-models"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cartesia/list-models', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cartesia/list-models", {});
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
	result, err := c.Run(ctx, "cartesia/list-models", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cartesia/list-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of models to return (default 50, max 100).  |
| `query` | string |  | Optional keyword filter matching model ID, modality, languages, or notes.  |
| `modality` | string |  | Optional modality filter ('tts' or 'stt').  |

## Details

This API returns a list of Cartesia text-to-speech (Sonic) and speech-to-text (Ink) models alongside their status, supported languages, and documentation links. It accepts optional filter parameters for modality, search keywords, and result counts. All parameters are optional, allowing callers to fetch all available models by sending an empty request.

### Use cases

- Retrieving the latest stable Sonic TTS model ID for voice synthesis pipelines.
- Checking which snapshot models are immutable for reproducible evaluation environments.
- Filtering models by modality to separate text-to-speech engines from speech-to-text engines.
- Locating the official documentation URL for a specific model release.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cartesia/list-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of models to return (default 50, max 100). |
| `modality` | string | No | Optional modality filter ('tts' or 'stt'). |
| `query` | string | No | Optional keyword filter matching model ID, modality, languages, or notes. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "docs_url": "https://docs.cartesia.ai/build-with-cartesia/tts-models/latest.md",
      "languages": null,
      "modality": "tts",
      "model_id": "sonic-3.6-YYYY-MM-DD",
      "notes": "Snapshotted, will never change. Recommended for: Customers who want to run internal evals before any updates",
      "release_date": null,
      "status": "Stable"
    }
  ],
  "modality": null,
  "query": null,
  "source_urls": [
    "https://docs.cartesia.ai/build-with-cartesia/tts-models/latest.md"
  ],
  "total_matches": 6
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items` | List of model objects matching the query parameters. |
| `items[].model_id` | The unique identifier string used to request the model in synthesis or transcription APIs. |
| `items[].modality` | The operational type of the model, such as 'tts' for text-to-speech or 'stt' for speech-to-text. |
| `items[].status` | The stability tier of the release, such as 'Stable' or 'Preview'. |
| `items[].notes` | Usage recommendations and lifecycle descriptions for the model. |
| `items[].docs_url` | URL pointing to the official documentation page for the model. |
| `total_matches` | The total number of models matching the request filters before pagination limits are applied. |
| `source_urls` | List of documentation source URLs used to compile the model metadata. |

### Notes

- The `limit` parameter defaults to 50 and accepts a maximum value of 100.
- The `modality` parameter only accepts either 'tts' or 'stt'.
- Fields such as `languages` and `release_date` may return `null` if the information is not specified for that model entry.
- For full documentation pages associated with these models, use the [cartesia/get-doc](get-doc.md) endpoint.
- Data comes from Cartesia and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cartesia/list-models.json`](../../../catalog/models/cartesia/list-models.json) · Store page: https://www.sandbase.ai/model/cartesia/list-models
