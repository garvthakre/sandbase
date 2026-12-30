# Virlo Creator Leaderboard API: pricing, parameters and code examples

`virlo/creator-leaderboard` · data API · Virlo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/virlo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=virlo%2Fcreator-leaderboard#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Who leads a niche on short-form platforms right now; combine with niche_benchmarks for context.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=virlo%2Fcreator-leaderboard#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=virlo%2Fcreator-leaderboard#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "virlo/creator-leaderboard"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('virlo/creator-leaderboard', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("virlo/creator-leaderboard", {});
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
	result, err := c.Run(ctx, "virlo/creator-leaderboard", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/virlo/creator-leaderboard` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `niche` | string |  | Virlo niche slug to keep, e.g. `fitness`, `us-politics`. Pattern: ^[a-z0-9][a-z0-9-]{0,63}$.  |

## Details

Returns creator leaderboards across tracked short-form video niches, ranked by a weighted performance score. You can optionally provide a niche slug to filter the results to a single content category.

### Use cases

- Identify the top-performing short-form creators within a specific content niche.
- Compare average video view counts against total follower counts to find high-reach accounts.
- Benchmark creator performance metrics across multiple categories simultaneously.
- Screen potential influencer marketing partners based on their weighted engagement scores and recent posting volume.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/virlo/creator-leaderboard" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `niche` | string | No | Virlo niche slug to keep, e.g. `fitness`, `us-politics`. Pattern: ^[a-z0-9][a-z0-9-]{0,63}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 12,
  "meta": {
    "count": 60,
    "is_fallback": false,
    "updated_at": "2026-12-25T15:38:26.784Z",
    "window_used": "per-niche top-views (idx_videos_niche_views)"
  },
  "niche": null,
  "niches": [
    {
      "creators": [
        {
          "avatar_url": "https://p19-common-sign.tiktokcdn-us.com/tos-useast5-avt-0068-tx/6cb860a8b5103345f19e27df72e6049e~tplv-tiktokx-cropcenter:1080:1080.jpeg?dr=9640&refresh_toke...",
          "avg_views": 117764345,
          "followers": 72671,
          "id": "35d8672b-bc8c-491f-a7ac-dababaf371d6",
          "nickname": "Justin",
          "username": "longislandorganics",
          "verified": false,
          "video_count": 2,
          "weighted_score": 82.73
        }
      ],
      "niche": "motivational"
    }
  ],
  "observed_at_ms": 1798437069512,
  "source_url": "https://virlo.ai/api/data/creator-leaderboard"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of niche categories returned in the response. |
| `meta.updated_at` | ISO 8601 timestamp indicating when the leaderboard data was last generated. |
| `niche` | The niche slug passed in the request filter, or null if all niches were requested. |
| `niches[].niche` | The category identifier for the grouped leaderboard, such as 'motivational' or 'basketball'. |
| `niches[].creators[].id` | UUID identifying the creator. |
| `niches[].creators[].username` | Platform handle or username for the creator account. |
| `niches[].creators[].followers` | Total follower count for the creator. |
| `niches[].creators[].avg_views` | Average views per video across the tracked sample window. |
| `niches[].creators[].video_count` | Number of videos evaluated for this creator within the current measurement window. |
| `niches[].creators[].weighted_score` | Calculated performance score used to rank creators within the niche. |

### Notes

- The optional `niche` parameter must match the slug pattern `^[a-z0-9][a-z0-9-]{0,63}$`, using slugs found in [virlo/niche-benchmarks](niche-benchmarks.md).
- Requesting a `niche` value that has no active leaderboard results in a `not_found` error response.
- When `niche` is omitted, the endpoint returns an array of top creators across all available niches.
- Data comes from Virlo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/virlo/creator-leaderboard.json`](../../../catalog/models/virlo/creator-leaderboard.json) · Store page: https://www.sandbase.ai/model/virlo/creator-leaderboard
