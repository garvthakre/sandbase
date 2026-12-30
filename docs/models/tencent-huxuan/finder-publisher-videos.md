# Tencent Huxuan Video Account Recent Videos API: pricing, parameters and code examples

`tencent-huxuan/finder-publisher-videos` · data API · Tencent Huxuan · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tencent-huxuan.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tencent-huxuan%2Ffinder-publisher-videos#inspect)

**Price:** $0.071429 per call · **Modes:** sync

List recent videos from a Tencent Huxuan Video Account creator across a selected date range and content category.

## Pricing

- **$0.071429 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tencent-huxuan%2Ffinder-publisher-videos#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tencent-huxuan%2Ffinder-publisher-videos#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tencent-huxuan/finder-publisher-videos", "appId": "sphubNYn8stSgto", "beginDate": "2026-12-01", "endDate": "2026-12-28"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tencent-huxuan/finder-publisher-videos', {'appId': 'sphubNYn8stSgto', 'beginDate': '2026-12-01', 'endDate': '2026-12-28'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tencent-huxuan/finder-publisher-videos", {
  "appId": "sphubNYn8stSgto",
  "beginDate": "2026-12-01",
  "endDate": "2026-12-28"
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
	result, err := c.Run(ctx, "tencent-huxuan/finder-publisher-videos", sandbase.Params{
		"appId": "sphubNYn8stSgto",
		"beginDate": "2026-12-01",
		"endDate": "2026-12-28",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tencent-huxuan/finder-publisher-videos` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | integer |  | Page number. The first page is 1. default `1` |
| `appId` | string | yes | Video Account creator app ID.  |
| `endDate` | string | yes | End date in yyyyMMdd format.  |
| `beginDate` | string | yes | Start date in yyyyMMdd format.  |
| `videoType` | string |  | Tencent Huxuan video type filter. Available Values: - `ALL`: All videos - `ORDER`: QQ Huxuan order videos - `HOT`: Hot videos - `PERSON`: Personal videos one of: `ALL`, `ORDER`, `HOT`, `PERSON`; default `"ALL"` |

## Details

This endpoint retrieves videos from a specific Tencent Huxuan Video Account creator within a chosen date window. It filters results by video categories such as all videos, order videos, hot videos, and personal videos. Requests require the creator application identifier along with start and end dates.

### Use cases

- Review recent uploads from a shortlisted creator to evaluate visual style and topic alignment.
- Filter for order videos to inspect sponsored content previously delivered by an account.
- Track high-performing hot videos to benchmark audience engagement metrics.
- Examine personal videos to analyze organic posting frequency and themes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tencent-huxuan/finder-publisher-videos" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"appId": "sphubNYn8stSgto", "beginDate": "2026-12-01", "endDate": "2026-12-28"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `appId` | string | Yes | Video Account creator app ID. |
| `videoType` | string | No | Tencent Huxuan video type filter.

Available Values:
- `ALL`: All videos
- `ORDER`: QQ Huxuan order videos
- `HOT`: Hot videos
- `PERSON`: Personal videos |
| `beginDate` | string | Yes | Start date in yyyyMMdd format. |
| `endDate` | string | Yes | End date in yyyyMMdd format. |
| `page` | integer | No | Page number. The first page is 1. |

### Notes

- The beginDate and endDate parameters define the search window for video retrieval.
- The videoType filter supports ALL, ORDER, HOT, and PERSON, defaulting to ALL.
- Pagination starts at page 1 via the page parameter.

### Pricing

$0.071429 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tencent-huxuan/finder-publisher-videos.json`](../../../catalog/models/tencent-huxuan/finder-publisher-videos.json) · Store page: https://www.sandbase.ai/model/tencent-huxuan/finder-publisher-videos
