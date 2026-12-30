# Mureka 9.6 Instrumental API: pricing, parameters and code examples

`mureka/9.6/instrumental` · audio model · Mureka · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../../docs/platforms/mureka.md) · [Browse by type](../../../../docs/INDEX.md#audio) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mureka%2F9.6%2Finstrumental#inspect)

**Price:** $0.15 per run · **Modes:** async

Mureka 9.6 Instrumental generates instrumental music without vocals from a text description or from an uploaded instrumental reference.

## Pricing

- **$0.15 per run** (USD)
- Formula: `0.15`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mureka%2F9.6%2Finstrumental#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mureka%2F9.6%2Finstrumental#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: async (default `async`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mureka/9.6/instrumental", "prompt": "Calm lo-fi beat with warm piano and soft vinyl crackle"}'
```

**Python** ([sdk/python](../../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mureka/9.6/instrumental', {'prompt': 'Calm lo-fi beat with warm piano and soft vinyl crackle'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mureka/9.6/instrumental", {
  "prompt": "Calm lo-fi beat with warm piano and soft vinyl crackle"
});
console.log(result.output ?? result.outputs ?? result);
```

**Go** · [Set up the Go module](../../../../sdk/go) and save as `main.go`. Run with `go run .`.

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
	result, err := c.Run(ctx, "mureka/9.6/instrumental", sandbase.Params{
		"prompt": "Calm lo-fi beat with warm piano and soft vinyl crackle",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

With plain HTTP, async runs return `{"id", "status": "pending"}`. Poll until `completed` or `failed`:

```bash
curl https://api.sandbase.ai/v1/run/$RUN_ID -H "Authorization: Bearer $SANDBASE_API_KEY"
```

## Parameters

| name | type | required | description |
|---|---|---|---|
| `prompt` | string |  | Description of the desired instrumental. Provide exactly one of `prompt` or `instrumental_id`.  |
| `instrumental_id` | string |  | Instrumental reference ID returned by `mureka/files/upload` with purpose `instrumental`. Provide exactly one of `prompt` or `instrumental_id`.  |

## Details

Mureka 9.6 Instrumental composes a vocal-free track from a `prompt` or an uploaded instrumental reference (`instrumental_id`).

### Fields

| Field | Type | Default | Notes |
|---|---|---|---|
| `prompt` | string, up to 1,024 chars | — | Describe the instrumental. One of `prompt` / `instrumental_id`. |
| `instrumental_id` | string | — | From `mureka/files/upload` (purpose `instrumental`). One of `prompt` / `instrumental_id`. |

### Output

- `url`: generated audio file.
- `song_id`: reusable ID for other Mureka models that accept `song_id`.
- `lyrics_sections`: timed lyric sections (times in milliseconds), when available.

### Billing

$0.15 per track. Each request returns one result.

| Request | Price |
|---|---|
| One track | $0.15 |
| 10 tracks | $1.50 |

Failed runs are not charged.

### Prompting

- Name genre, instruments, tempo and mood in `prompt`.

### Also on SandBase

Related: [`mureka/9.5/instrumental`](../9.5/instrumental.md), [`mureka/9/instrumental`](../9/instrumental.md).

---
Machine-readable: [`catalog/models/mureka/9.6/instrumental.json`](../../../../catalog/models/mureka/9.6/instrumental.json) · Store page: https://www.sandbase.ai/model/mureka/9.6/instrumental
