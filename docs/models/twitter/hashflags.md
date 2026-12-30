# Twitter Branded Hashflags API: pricing, parameters and code examples

`twitter/hashflags` · data API · Twitter · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/twitter.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twitter%2Fhashflags#inspect)

**Price:** variable (reference: $0.0003) · **Modes:** sync

List active and scheduled Twitter hashflags along with their custom emoji icons and campaign date ranges. Requires no input parameters.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.0003**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Fhashflags#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Fhashflags#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twitter/hashflags"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twitter/hashflags', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twitter/hashflags", {});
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
	result, err := c.Run(ctx, "twitter/hashflags", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twitter/hashflags` with the body above minus `model`.

## Details

This endpoint returns a list of Twitter hashflags, which are branded hashtags paired with custom emoji graphics. Each entry includes the hashtag string, image asset URL, and start and end timestamps. No request parameters are required.

### Use cases

- Render custom branded emojis alongside matching hashtags in third-party client interfaces.
- Monitor brand sponsorship campaigns and their scheduled promotional runtimes.
- Archive custom emoji artwork associated with branded hashtag events.
- Identify which promotional hashtags currently display custom graphics to inform social media strategies.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twitter/hashflags" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "hashflags": [
      {
        "endsUtc": 1799593140,
        "hashtag": "2030年までの目標",
        "image": "https://abs.twimg.com/hashflags/BF-16606_Zoff_INFO_BrandedLikes_Hashmoji_after_v2/BF-16606_Zoff_INFO_BrandedLikes_Hashmoji_after_v2.png",
        "startsUtc": 1791644400
      }
    ]
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `found` | Indicates whether the query successfully retrieved hashflag data. |
| `data` | Top-level container object for the returned hashflag list. |
| `data.hashflags[]` | Array of branded hashtag records. |
| `data.hashflags[].hashtag` | The hashtag text string linked to the custom emoji. |
| `data.hashflags[].image` | Direct URL to the PNG image file used for the custom hashtag emoji. |
| `data.hashflags[].startsUtc` | Unix timestamp in seconds indicating when the hashflag emoji becomes active. |
| `data.hashflags[].endsUtc` | Unix timestamp in seconds indicating when the hashflag emoji expires. |

### Notes

- The request takes an empty body and requires no query parameters.
- Active windows are provided as UTC Unix timestamps in seconds.
- Results are returned in a single batch without cursor or offset pagination.

### Pricing

Billed at the data source's reported cost for the call, at most $0.0003 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twitter/hashflags.json`](../../../catalog/models/twitter/hashflags.json) · Store page: https://www.sandbase.ai/model/twitter/hashflags
