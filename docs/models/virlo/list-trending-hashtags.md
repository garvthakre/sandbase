# Virlo List Trending Hashtags API: pricing, parameters and code examples

`virlo/list-trending-hashtags` · data API · Virlo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/virlo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=virlo%2Flist-trending-hashtags#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Which hashtags currently carry the most views across Virlo's tracked short-form posts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=virlo%2Flist-trending-hashtags#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=virlo%2Flist-trending-hashtags#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "virlo/list-trending-hashtags"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('virlo/list-trending-hashtags', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("virlo/list-trending-hashtags", {});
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
	result, err := c.Run(ctx, "virlo/list-trending-hashtags", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/virlo/list-trending-hashtags` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum hashtags to return (1-200), from the top of the ranking.  |

## Details

This API returns a list of up to 200 trending hashtags ranked by total views across tracked short-form video posts. Each entry includes aggregated view counts, like counts, average views per video, video counts, and dominant niche classifications. It accepts an optional limit parameter to restrict the number of returned hashtags.

### Use cases

- Identify high-volume hashtags currently driving views across short-form platforms.
- Calculate engagement ratios by comparing total likes against total views for specific tags.
- Benchmark average video performance for specialized tags against broad discovery tags.
- Screen for fast-growing content categories using the dominant niche associated with each tag.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/virlo/list-trending-hashtags" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum hashtags to return (1-200), from the top of the ranking. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 50,
  "hashtags": [
    {
      "avg_views": 442361,
      "hashtag": "fyp",
      "top_niche": "unknown",
      "total_likes": 7074469,
      "total_views": 64584686,
      "video_count": 146
    }
  ],
  "observed_at_ms": 1798437070620,
  "source_url": "https://virlo.ai/api/data/trending-hashtags",
  "total": 200
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of hashtag records returned in the current response. |
| `total` | The total number of ranked hashtags available in the dataset. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the ranking data was recorded. |
| `hashtags[].hashtag` | The name of the hashtag without the leading hash symbol. |
| `hashtags[].total_views` | Cumulative view count across all tracked videos featuring this hashtag. |
| `hashtags[].total_likes` | Cumulative like count across all tracked videos featuring this hashtag. |
| `hashtags[].avg_views` | Mean number of views per video using this hashtag. |
| `hashtags[].video_count` | The number of tracked videos containing this hashtag. |
| `hashtags[].top_niche` | The primary content category or niche associated with the hashtag. |

### Notes

- The limit parameter accepts an integer from 1 to 200 to truncate the list from the top of the ranking.
- Hashtags are ordered in descending order by total_views.
- To analyze broader pattern changes across short-form content, compare this dataset with [virlo/list-emerging-trends](list-emerging-trends.md) or inspect specific high-performing posts using [virlo/list-top-videos](list-top-videos.md).
- Data comes from Virlo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/virlo/list-trending-hashtags.json`](../../../catalog/models/virlo/list-trending-hashtags.json) · Store page: https://www.sandbase.ai/model/virlo/list-trending-hashtags
