# Cartesia Usage Pricing API: pricing, parameters and code examples

`cartesia/get-pricing` · data API · Cartesia · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cartesia.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cartesia%2Fget-pricing#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking current Cartesia usage pricing for TTS, STT, Infill, and Managed Voice Agents.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cartesia%2Fget-pricing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cartesia%2Fget-pricing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cartesia/get-pricing"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cartesia/get-pricing', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cartesia/get-pricing", {});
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
	result, err := c.Run(ctx, "cartesia/get-pricing", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cartesia/get-pricing` with the body above minus `model`.

## Details

This API returns Cartesia billing structures and usage rates across Managed Voice Agents, Text-to-Speech (TTS), and Speech-to-Text (STT) capabilities. It requires no request parameters and outputs model rates, endpoint credit costs, and telephony expenses.

### Use cases

- Estimating ongoing operational costs for streaming speech-to-text across different endpoints.
- Calculating per-minute expenses when provisioning managed voice agents with telephony numbers.
- Projecting credit consumption for character-based text-to-speech generation pipelines.
- Comparing transcription billing rates across supported models and audio durations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cartesia/get-pricing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agents": [
    {
      "feature": "Agent calling",
      "notes": "Base rate for all voice agent calls",
      "price_per_minute": "$0.03"
    }
  ],
  "overview": [
    {
      "capability": "Agents",
      "cost": "Billed per minute in USD, not credits",
      "endpoint": "Managed Agents"
    }
  ],
  "source_url": "https://docs.cartesia.ai/pricing.md",
  "stt_rates": [
    {
      "endpoint": "/stt/websocket",
      "ink_2_and_preview": "3 credits per second of audio",
      "ink_whisper": "1 credit per second of audio"
    }
  ],
  "summary": "How Cartesia charges for usage",
  "title": "Pricing"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | Title of the pricing information page. |
| `summary` | High-level description of Cartesia usage billing. |
| `source_url` | Web URL to the original documentation file containing the pricing terms. |
| `overview[].capability` | Platform feature category, such as Agents, TTS, or STT. |
| `overview[].cost` | General billing unit and pricing metric applied to the capability. |
| `overview[].endpoint` | Applicable API endpoint paths or service identifiers for the capability. |
| `agents[].feature` | Name of the agent calling feature or optional add-on. |
| `agents[].price_per_minute` | Cost charged per minute for the agent feature, formatted as a currency string. |
| `stt_rates[].endpoint` | Speech-to-text endpoint path corresponding to the rate structure. |
| `stt_rates[].ink_whisper` | Credit consumption rate per second or duration of audio for the ink_whisper model. |

### Notes

- This endpoint accepts an empty request body and takes no query or path parameters.
- Costs are structured either in credits scaled by characters or audio duration, or as direct per-minute rates for voice agents.
- To review available model identifiers and architectures alongside these rates, refer to [cartesia/list-models](list-models.md).
- Data comes from Cartesia and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cartesia/get-pricing.json`](../../../catalog/models/cartesia/get-pricing.json) · Store page: https://www.sandbase.ai/model/cartesia/get-pricing
