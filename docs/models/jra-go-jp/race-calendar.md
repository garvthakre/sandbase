# JRA horse racing Race Calendar API: pricing, parameters and code examples

`jra-go-jp/race-calendar` · data API · JRA horse racing · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/jra-horse-racing.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=jra-go-jp%2Frace-calendar#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find which JRA races ran or run on a date or at a racecourse, and their race_ids for race_card, odds and results.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=jra-go-jp%2Frace-calendar#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=jra-go-jp%2Frace-calendar#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "jra-go-jp/race-calendar", "date": "2024-05-26"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('jra-go-jp/race-calendar', {'date': '2024-05-26'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("jra-go-jp/race-calendar", {
  "date": "2024-05-26"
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
	result, err := c.Run(ctx, "jra-go-jp/race-calendar", sandbase.Params{
		"date": "2024-05-26",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/jra-go-jp/race-calendar` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | Date in Japan, YYYY-MM-DD; returns its meetings with every race.  |
| `month` | string |  | Month, YYYY-MM; returns its meeting days without races.  |
| `racecourse` | string |  | Limit to one racecourse (English or Japanese name, or code 01-10).  |

## Details

This API provides Japan Racing Association (JRA) race calendar data dating back to 1986, including meeting identifiers and full race schedules. Querying by a specific date returns all meetings and individual race details, while querying by month returns scheduled meeting days. It accepts a date, month, and an optional racecourse filter.

### Use cases

- Retrieve race IDs for a specific weekend to fetch downstream race cards or betting odds.
- Check whether race results have been officially published for a scheduled event.
- List all racing days scheduled at a specific racecourse across an entire month.
- Identify track surface, distance, and field size for historical races run on a given date.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/jra-go-jp/race-calendar" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"date": "2024-05-26"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | Date in Japan, YYYY-MM-DD; returns its meetings with every race. |
| `month` | string | No | Month, YYYY-MM; returns its meeting days without races. |
| `racecourse` | string | No | Limit to one racecourse (English or Japanese name, or code 01-10). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "date": "2024-05-26",
  "meetings": [
    {
      "date": "2024-05-26",
      "day_number": 12,
      "label_ja": "2回東京12日",
      "meeting_number": 2,
      "racecourse": {
        "code": "05",
        "name": "Tokyo",
        "name_ja": "東京"
      },
      "races": [
        {
          "conditions_ja": "3歳未勝利牝［指定］",
          "date": "2024-05-26",
          "day_number": 12,
          "distance_m": 1600,
          "grade": null,
          "meeting_number": 2,
          "name": "3歳未勝利牝［指定］",
          "post_time": null,
          "race_code": "202405021201",
          "race_id": "2024052605021201",
          "race_number": 1,
          "racecourse": {
            "code": "05",
            "name": "Tokyo",
            "name_ja": "東京"
          },
          "results_published": true,
          "runners": 16,
          "surface": "dirt"
        }
      ]
    }
  ],
  "month": "2024-05",
  "observed_at_ms": 1798478290117,
  "racecourse": null,
  "source": {
    "name": "JRA (Japan Racing Association)",
    "url": "https://www.jra.go.jp/JRADB/accessS.html?CNAME=pw01skl10202405/EB"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `date` | The queried date in YYYY-MM-DD format (Japan Standard Time). |
| `meetings[].day_number` | The sequential day number of the current fixture at the specified racecourse. |
| `meetings[].racecourse.code` | The two-digit unique code representing the JRA racecourse (e.g., '05' for Tokyo). |
| `meetings[].races[].race_id` | The unique 16-digit race identifier used to query detailed race card and results endpoints. |
| `meetings[].races[].race_number` | The race card program number within the specific meeting day. |
| `meetings[].races[].distance_m` | The total distance of the race expressed in meters. |
| `meetings[].races[].surface` | The track surface type, such as 'dirt' or 'turf'. |
| `meetings[].races[].runners` | The total number of entered horses participating in the race. |
| `meetings[].races[].results_published` | A boolean indicating whether the final race results have been published. |

### Notes

- Querying with 'date' (YYYY-MM-DD) returns full race schedules, whereas querying with 'month' (YYYY-MM) returns meeting days without individual races.
- You can filter results using the 'racecourse' parameter via its English name, Japanese name, or two-digit code (01 to 10).
- Use the returned 'race_id' to query detailed entry data in jra-go-jp/race-card or final outcomes in [jra-go-jp/results](results.md).
- Data comes from JRA horse racing and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/jra-go-jp/race-calendar.json`](../../../catalog/models/jra-go-jp/race-calendar.json) · Store page: https://www.sandbase.ai/model/jra-go-jp/race-calendar
