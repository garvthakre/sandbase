# Virlo Niche Benchmarks API: pricing, parameters and code examples

`virlo/niche-benchmarks` · data API · Virlo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/virlo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=virlo%2Fniche-benchmarks#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Baseline performance per niche to judge whether a post or creator is over- or under-performing.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=virlo%2Fniche-benchmarks#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=virlo%2Fniche-benchmarks#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "virlo/niche-benchmarks"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('virlo/niche-benchmarks', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("virlo/niche-benchmarks", {});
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
	result, err := c.Run(ctx, "virlo/niche-benchmarks", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/virlo/niche-benchmarks` with the body above minus `model`.

## Details

Returns performance benchmark metrics across tracked content niches, including median view counts, median engagement rates, and creator activity levels. The endpoint takes no input parameters and returns a complete list of benchmarked niches.

### Use cases

- Assess whether an individual creator or video is outperforming standard engagement rates for their vertical.
- Compare median view volumes across niches to evaluate market reach potential.
- Determine typical posting frequency per creator within specific content categories.
- Retrieve the standard list of niche slugs to filter queries in creator analysis workflows.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/virlo/niche-benchmarks" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "meta": {
    "count": 20,
    "is_fallback": false,
    "updated_at": "2026-12-25T15:06:03.631Z",
    "window_used": "per-niche top-views (idx_videos_niche_views)"
  },
  "niches": [
    {
      "creator_count": 254,
      "median_engagement_rate": 10.54,
      "median_views": 20444816,
      "niche": "motivational",
      "video_count": 300,
      "videos_per_creator": 1.2
    }
  ],
  "observed_at_ms": 1798437073579,
  "source_url": "https://virlo.ai/api/data/niche-benchmarks"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of niches included in the response. |
| `meta.updated_at` | ISO 8601 timestamp showing when the benchmark dataset was last recalculated. |
| `meta.window_used` | Description of the data index or window criteria used to generate the benchmarks. |
| `niches[].niche` | Slug identifier for the content niche. |
| `niches[].creator_count` | Total number of unique creators sampled in the niche during the observation window. |
| `niches[].video_count` | Total number of videos evaluated in the niche during the observation window. |
| `niches[].median_views` | Median view count of the sampled videos in the niche. |
| `niches[].median_engagement_rate` | Median engagement rate expressed as a percentage. |
| `niches[].videos_per_creator` | Average number of tracked videos per creator in this category. |

### Notes

- The endpoint does not require any request body or query parameters and does not support pagination.
- The `niche` slugs match the category vocabulary used by [virlo/creator-leaderboard](creator-leaderboard.md).
- Timestamp `observed_at_ms` reports the data capture time as a Unix epoch timestamp in milliseconds.
- Data comes from Virlo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/virlo/niche-benchmarks.json`](../../../catalog/models/virlo/niche-benchmarks.json) · Store page: https://www.sandbase.ai/model/virlo/niche-benchmarks
