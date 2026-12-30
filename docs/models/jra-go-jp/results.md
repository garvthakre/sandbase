# JRA horse racing Results API: pricing, parameters and code examples

`jra-go-jp/results` · data API · JRA horse racing · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/jra-horse-racing.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=jra-go-jp%2Fresults#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For results, finishing order, cancellations or payouts of a JRA race, or the full field of a past race.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=jra-go-jp%2Fresults#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=jra-go-jp%2Fresults#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "jra-go-jp/results", "race_id": "2026112905050812"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('jra-go-jp/results', {'race_id': '2026112905050812'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("jra-go-jp/results", {
  "race_id": "2026112905050812"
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
	result, err := c.Run(ctx, "jra-go-jp/results", sandbase.Params{
		"race_id": "2026112905050812",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/jra-go-jp/results` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A jra.go.jp race card, odds or results URL with CNAME (accessD/accessO/accessS.html?CNAME=...). Pattern: ^https?://(www\.)?jra\.go\.jp/JRADB/.+.  |
| `date` | string |  | Race date in Japan, YYYY-MM-DD. Use with racecourse and race_number.  |
| `race_id` | string |  | 16-digit race_id from race_calendar or another function, e.g. 2026112905050812. Pattern: ^[0-9]{16}$.  |
| `racecourse` | string |  | JRA racecourse: English or Japanese name (Tokyo, 東京, Nakayama, 中山, Kyoto, Hanshin, Chukyo, Niigata, Fukushima, Kokura, Sapporo, Hakodate) or code 01-10.  |
| `race_number` | number |  | Race number on the day, 1-12.  |

## Details

This API retrieves official Japan Racing Association (JRA) race results dating back to 1986. It provides complete finishing orders, runner performance metrics, betting payouts, sectional splits, and stewards' inquiry notes. Races can be queried using a 16-digit race ID, a JRA URL, or a combination of date, racecourse, and race number.

### Use cases

- Auditing finishing orders, margins, and running times for historical JRA race meetings.
- Fetching official dividend payouts across win, place, and exotic betting pools.
- Analyzing sectional pace data using furlong splits and corner running positions.
- Tracking runner statuses such as scratches, non-finishers, or steward disqualifications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/jra-go-jp/results" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"race_id": "2026112905050812"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | Race date in Japan, YYYY-MM-DD. Use with racecourse and race_number. |
| `race_id` | string | No | 16-digit race_id from race_calendar or another function, e.g. 2026112905050812. Pattern: ^[0-9]{16}$. |
| `race_number` | number | No | Race number on the day, 1-12. |
| `racecourse` | string | No | JRA racecourse: English or Japanese name (Tokyo, 東京, Nakayama, 中山, Kyoto, Hanshin, Chukyo, Niigata, Fukushima, Kokura, Sapporo, Hakodate) or code 01-10. |
| `url` | string | No | A jra.go.jp race card, odds or results URL with CNAME (accessD/accessO/accessS.html?CNAME=...). Pattern: ^https?://(www\.)?jra\.go\.jp/JRADB/.+. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "age_condition_ja": "3歳以上",
  "class_ja": "オープン",
  "closing_splits_ja": "4F 47.6 - 3F 35.9",
  "corner_orders": [
    {
      "corner_ja": "1コーナー",
      "order": "2-3(4,15)10,6(8,14)(5,17)(9,16)1,12(7,13)18-11"
    }
  ],
  "course_ja": "芝・左",
  "date": "2026-11-29",
  "day_number": 8,
  "direction": "left",
  "distance_m": 2400,
  "edition_ja": "第46回",
  "furlong_splits_s": [
    12.5
  ],
  "going": {
    "turf": {
      "en": "good",
      "ja": "良"
    }
  },
  "grade": "G1",
  "incidents_ja": [
    "ゴリアット号の騎手Ｃ．スミヨンは、最後の直線コースでの鞭の使用について戒告。"
  ],
  "meeting_number": 5,
  "name": "ジャパンカップ",
  "observed_at_ms": 1798478288686,
  "payouts": [
    {
      "bet_type": "win",
      "bet_type_ja": "単勝",
      "combination": "8",
      "payout_yen": 400,
      "popularity": 1
    }
  ],
  "post_time": "15:40",
  "prize_money_10k_yen": [
    50000
  ],
  "race_code": "202605050812",
  "race_id": "2026112905050812",
  "race_number": 12,
  "racecourse": {
    "code": "05",
    "name": "Tokyo",
    "name_ja": "東京"
  },
  "rules_ja": "（国際）（指定）",
  "runners": [
    {
      "age": 5,
      "body_weight_change_kg": null,
      "body_weight_kg": 490,
      "bracket": 4,
      "corner_positions": [
        7
      ],
      "finish_position": 1,
      "horse": {
        "horse_id": "2021190002",
        "name": "オンブズマン",
        "url": "https://www.jra.go.jp/JRADB/accessU.html?CNAME=pw01dud102021190002/55"
      },
      "horse_number": 8,
      "jockey": {
        "id": null,
        "name": "W.ビュイック"
      },
      "last_3f_s": 34.4,
      "margin_ja": null,
      "place_ja": "1",
      "popularity": 1,
      "sex": {
        "en": "colt_or_horse",
        "ja": "牡"
      },
      "status": "finished",
      "time": "2:22.7",
      "trainer": {
        "id": null,
        "name": "J&T ゴスデン"
      },
      "weight_carried_kg": 58
    }
  ],
  "source": {
    "name": "JRA (Japan Racing Association)",
    "url": "https://www.jra.go.jp/JRADB/accessS.html?CNAME=pw01sde1005202605081220261129/D8"
  },
  "surface": "turf",
  "weather_ja": "晴",
  "weight_rule_ja": "定量"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `race_id` | The unique 16-digit race identifier. |
| `going.turf.en` | English track condition description for turf surfaces, such as 'good'. |
| `furlong_splits_s[]` | Sectional split times measured in seconds for each 200-meter furlong. |
| `corner_orders[].order` | Diagram string showing relative runner positions and groupings around a specific corner. |
| `payouts[].payout_yen` | Bet payout return amount in Japanese yen for a 100-yen stake. |
| `runners[].finish_position` | Numerical finishing order of the horse, or null if unplaced or disqualified. |
| `runners[].last_3f_s` | Time in seconds taken by the horse to complete the final 3 furlongs (600 meters). |
| `runners[].body_weight_kg` | Recorded body weight of the horse on race day in kilograms. |
| `runners[].status` | Participation status of the runner, such as 'finished', scratched, excluded, or disqualified. |
| `incidents_ja[]` | Official stewards' inquiry notices and race incident notes recorded in Japanese. |

### Notes

- Races not yet run return a not_found response; for scheduled entries before a race, consult jra-go-jp/race-card.
- Identify a race by passing a 16-digit `race_id` (discoverable via [jra-go-jp/race-calendar](race-calendar.md)), a valid `url` containing a CNAME parameter, or all three of `date`, `racecourse`, and `race_number` together.
- The `racecourse` field accepts either standardized codes (01 to 10) or English and Japanese track names.
- Data comes from JRA horse racing and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/jra-go-jp/results.json`](../../../catalog/models/jra-go-jp/results.json) · Store page: https://www.sandbase.ai/model/jra-go-jp/results
