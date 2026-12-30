# Baidu Tieba Hot Discussion List API: pricing, parameters and code examples

`tieba/hot-list` · data API · Baidu Tieba · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/baidu-tieba.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tieba%2Fhot-list#inspect)

**Price:** $0.042857 per call · **Modes:** sync

List ranked topics from Baidu Tieba's public Hot Discussion List, including discussion popularity metrics and original thread links without requiring input parameters.

## Pricing

- **$0.042857 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tieba%2Fhot-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tieba%2Fhot-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tieba/hot-list"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tieba/hot-list', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tieba/hot-list", {});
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
	result, err := c.Run(ctx, "tieba/hot-list", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tieba/hot-list` with the body above minus `model`.

## Details

This endpoint retrieves the real-time public Hot Discussion List from Baidu Tieba. Each returned item contains the ranked topic title, popularity score, and direct thread link. The request does not require any input parameters.

### Use cases

- Track emerging topics and viral debates across Chinese online forums.
- Monitor brand mentions and cultural trends appearing on public community leaderboards.
- Collect active thread URLs for automated social sentiment analysis.
- Evaluate community engagement levels across top-ranked discussion categories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tieba/hot-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Notes

- The request body is empty and requires no parameters.
- The returned ranking reflects a real-time snapshot of the public leaderboard.
- This endpoint does not support pagination parameters.

### Pricing

$0.042857 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tieba/hot-list.json`](../../../catalog/models/tieba/hot-list.json) · Store page: https://www.sandbase.ai/model/tieba/hot-list
