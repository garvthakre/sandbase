# JRA horse racing Track Condition API: pricing, parameters and code examples

`jra-go-jp/track-condition` · data API · JRA horse racing · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/jra-horse-racing.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=jra-go-jp%2Ftrack-condition#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For the current going, cushion value or moisture of a JRA racecourse racing this week.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=jra-go-jp%2Ftrack-condition#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=jra-go-jp%2Ftrack-condition#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "jra-go-jp/track-condition"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('jra-go-jp/track-condition', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("jra-go-jp/track-condition", {});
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
	result, err := c.Run(ctx, "jra-go-jp/track-condition", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/jra-go-jp/track-condition` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `racecourse` | string |  | One racecourse (English or Japanese name, or code); omit for all of this week's.  |

## Details

Current JRA track condition (馬場情報) for this week's racecourses: going for turf and dirt with its as-of time, weather, turf rail setting, turf cushion values and turf/dirt moisture content at the finish and the fourth corner, each with its measurement timestamp.

### When to use

For the current going, cushion value or moisture of a JRA racecourse racing this week. JRA posts it only for the racecourses of the current or latest race week; earlier conditions are in results (going per race).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/jra-go-jp/track-condition" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `racecourse` | string | No | One racecourse (English or Japanese name, or code); omit for all of this week's. |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1765075200000,
  "racecourses": [
    {
      "cushion_values": [
        {
          "measured_at_jst": "2026-12-06T07:00:00+09:00",
          "value": 10.1
        }
      ],
      "date": "2026-12-06",
      "going": {
        "as_of_ja": "12月4日（金曜）正午現在",
        "as_of_jst": "2026-12-04T12:00:00+09:00",
        "dirt": {
          "en": "good",
          "ja": "良"
        },
        "turf": {
          "en": "good",
          "ja": "良"
        },
        "weather_ja": "晴"
      },
      "meeting_ja": "第5回中山競馬第2日",
      "moisture": [
        {
          "dirt_finish_pct": 3.1,
          "dirt_fourth_corner_pct": 3.6,
          "measured_at_jst": "2026-12-06T06:00:00+09:00",
          "note_ja": null,
          "turf_finish_pct": 9.5,
          "turf_fourth_corner_pct": 11.1
        }
      ],
      "racecourse": {
        "code": "06",
        "name": "Nakayama",
        "name_ja": "中山"
      },
      "turf_course_in_use": "A"
    }
  ],
  "source": {
    "name": "JRA (Japan Racing Association)",
    "url": "https://www.jra.go.jp/keiba/baba/"
  }
}
```

### Notes

- Data comes from JRA horse racing and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/jra-go-jp/track-condition.json`](../../../catalog/models/jra-go-jp/track-condition.json) · Store page: https://www.sandbase.ai/model/jra-go-jp/track-condition
