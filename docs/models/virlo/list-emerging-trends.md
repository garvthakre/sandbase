# Virlo List Emerging Trends API: pricing, parameters and code examples

`virlo/list-emerging-trends` · data API · Virlo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/virlo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=virlo%2Flist-emerging-trends#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

What US short-form video is about right now (topical radar: news, celebrities, entertainment), or with `source: formats` which reusable sounds and formats creators are picking up, with example posts to inspect.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=virlo%2Flist-emerging-trends#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=virlo%2Flist-emerging-trends#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "virlo/list-emerging-trends"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('virlo/list-emerging-trends', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("virlo/list-emerging-trends", {});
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
	result, err := c.Run(ctx, "virlo/list-emerging-trends", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/virlo/list-emerging-trends` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum trends to return after filtering; all when omitted.  |
| `source` | string |  | `radar` reads only the topical radar (not_found while it is on its empty fallback); `formats` reads the reusable sounds and formats on virlo.ai/trends. Omit for the radar, falling back to the formats while the radar is…  |
| `status` | string |  | Keep only trends with this lifecycle status: `new`, `rising`, `steady`, `fading` on the radar; `new`, `rising`, `peaking`, `fading` on the formats. Any other value is invalid_input. A valid status can match nothing…  |

## Details

This API returns emerging short-form video trends from either a topical radar covering US subjects or an hourly catalog of reusable creator formats and audio memes. It provides trend descriptions, lifecycle statuses, view counts, and exemplar video posts. All query parameters are optional, allowing requests without inputs or with filters for source, lifecycle status, and result count limit.

### Use cases

- Detecting breakout news, entertainment, and sports topics across US short-form video.
- Identifying reusable sound memes and video concepts gaining creator adoption over the last 7 days.
- Filtering trends by lifecycle stage to catch concepts in the new or rising phase.
- Extracting exemplar video URLs and thumbnails for creative reference and format breakdown.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/virlo/list-emerging-trends" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum trends to return after filtering; all when omitted. |
| `source` | string | No | `radar` reads only the topical radar (not_found while it is on its empty fallback); `formats` reads the reusable sounds and formats on virlo.ai/trends. Omit for the radar, falling back to the formats while the radar is empty. |
| `status` | string | No | Keep only trends with this lifecycle status: `new`, `rising`, `steady`, `fading` on the radar; `new`, `rising`, `peaking`, `fading` on the formats. Any other value is invalid_input. A valid status can match nothing (count 0, total above 0). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "as_of": "2026-12-28T04:37:00.028635+00:00",
  "count": 12,
  "meta": {
    "count": 0,
    "is_fallback": true,
    "updated_at": "2026-12-28T05:49:20.572Z",
    "window_used": "region: us"
  },
  "observed_at_ms": 1798437068089,
  "source": "trends_page",
  "source_url": "https://virlo.ai/trends",
  "status": null,
  "total": 12,
  "trends": [
    {
      "creators_7d": 404,
      "creators_prev_7d": 4,
      "description": "Lip-sync to Gojo Satoru's 'Hollow Purple' speech from Jujutsu Kaisen while using a filter that creates a purple energy sphere or performing a related action.",
      "exemplar_count": null,
      "first_seen": "2026-11-18",
      "name": "Gojo Hollow Purple imaginary mass trend",
      "status": "new",
      "top_exemplars": [
        {
          "author": {
            "avatar_url": null,
            "username": "@antdacat",
            "verified": null
          },
          "platform": "tiktok",
          "publish_date": null,
          "thumbnail_url": "https://media.virlo.ai/thumbnails/45bacf99e3049cb7849704771cb5e68e925bb11a910aa79708dd34be9be5b839.jpg",
          "url": "https://www.tiktok.com/@antdacat/video/7721679535313308958",
          "video_id": "d07d39f0-93ef-4563-851d-98722849a056",
          "views": 19270598
        }
      ],
      "trend_type": "sound_meme",
      "url": "https://virlo.ai/trends/gojo-hollow-purple-imaginary-mass",
      "views_per_hour": null,
      "views_total": 178019113
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `source` | Identifier of the data source that answered the request, such as `trends_page` or `radar`. |
| `meta.is_fallback` | Boolean indicating whether the response fell back to the formats feed because the primary radar returned zero items. |
| `trends[].name` | The title or label describing the trend. |
| `trends[].status` | The lifecycle stage of the trend, such as `new`, `rising`, `steady`, `peaking`, or `fading`. |
| `trends[].creators_7d` | Number of distinct creators who published videos using this trend within the last 7 days. |
| `trends[].views_total` | Cumulative total view count across videos associated with the trend. |
| `trends[].top_exemplars[].url` | Direct URL to an example social video demonstrating the trend. |
| `trends[].top_exemplars[].views` | Total view count recorded for the specific exemplar video. |

### Notes

- By default, the endpoint reads from the topical radar and only serves format trends if the radar returns zero rows; pass `source: formats` or `source: radar` to target an exact source.
- The `status` filter accepts `new`, `rising`, `steady`, or `fading` for the radar, and `new`, `rising`, `peaking`, or `fading` for formats; unknown values return an `invalid_input` error.
- Filtering by `status` happens after data retrieval, so `count` can be 0 while `total` remains greater than 0 if no trend matches that status.
- For top-performing short-form content and messaging angles, combine with [virlo/list-top-videos](list-top-videos.md) and [virlo/list-viral-hooks](list-viral-hooks.md).
- Data comes from Virlo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/virlo/list-emerging-trends.json`](../../../catalog/models/virlo/list-emerging-trends.json) · Store page: https://www.sandbase.ai/model/virlo/list-emerging-trends
