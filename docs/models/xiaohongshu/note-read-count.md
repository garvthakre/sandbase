# Xiaohongshu Note Read Count and Details API: pricing, parameters and code examples

`xiaohongshu/note-read-count` · data API · Xiaohongshu · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/xiaohongshu.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=xiaohongshu%2Fnote-read-count#inspect)

**Price:** $0.071429 per call · **Modes:** sync

Get detailed metadata and available read count statistics for a specific Xiaohongshu post using its note ID.

## Pricing

- **$0.071429 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=xiaohongshu%2Fnote-read-count#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=xiaohongshu%2Fnote-read-count#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "xiaohongshu/note-read-count", "noteId": "6af1184a0000000033019d09"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('xiaohongshu/note-read-count', {'noteId': '6af1184a0000000033019d09'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("xiaohongshu/note-read-count", {
  "noteId": "6af1184a0000000033019d09"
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
	result, err := c.Run(ctx, "xiaohongshu/note-read-count", sandbase.Params{
		"noteId": "6af1184a0000000033019d09",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/xiaohongshu/note-read-count` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `noteId` | string | yes | The unique note ID on Xiaohongshu.  |

## Details

This endpoint returns comprehensive post details and reported read counts for a single Xiaohongshu note. It requires a valid note ID string in the request body. Teams can use this data to inspect individual post metrics and analyze viewer engagement.

### Use cases

- Track view and read count changes over time for brand-sponsored notes.
- Verify engagement and exposure metrics for influencer collaboration campaigns.
- Compare reader counts across different content topics to identify high-performing formats.
- Archive historical reach metrics for internal social media performance reporting.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/xiaohongshu/note-read-count" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"noteId": "6af1184a0000000033019d09"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `noteId` | string | Yes | The unique note ID on Xiaohongshu. |

### Notes

- Requires a valid Xiaohongshu note identifier passed in the noteId parameter.
- Read counts are included only when made available by the platform for the target post.
- Each request retrieves data for a single note ID.

### Pricing

$0.071429 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/xiaohongshu/note-read-count.json`](../../../catalog/models/xiaohongshu/note-read-count.json) · Store page: https://www.sandbase.ai/model/xiaohongshu/note-read-count
