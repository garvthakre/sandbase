# JRA horse racing Odds API: pricing, parameters and code examples

`jra-go-jp/odds` · data API · JRA horse racing · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/jra-horse-racing.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=jra-go-jp%2Fodds#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For a JRA race's win and place odds or implied probabilities (1/odds), live on race day or final afterwards.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=jra-go-jp%2Fodds#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=jra-go-jp%2Fodds#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "jra-go-jp/odds", "race_id": "2026112905050812"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('jra-go-jp/odds', {'race_id': '2026112905050812'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("jra-go-jp/odds", {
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
	result, err := c.Run(ctx, "jra-go-jp/odds", sandbase.Params{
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

Same call via the path form: `POST /v1/api/jra-go-jp/odds` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A jra.go.jp race card, odds or results URL with CNAME (accessD/accessO/accessS.html?CNAME=...). Pattern: ^https?://(www\.)?jra\.go\.jp/JRADB/.+.  |
| `date` | string |  | Race date in Japan, YYYY-MM-DD. Use with racecourse and race_number.  |
| `race_id` | string |  | 16-digit race_id from race_calendar or another function, e.g. 2026112905050812. Pattern: ^[0-9]{16}$.  |
| `racecourse` | string |  | JRA racecourse: English or Japanese name (Tokyo, 東京, Nakayama, 中山, Kyoto, Hanshin, Chukyo, Niigata, Fukushima, Kokura, Sapporo, Hakodate) or code 01-10.  |
| `race_number` | number |  | Race number on the day, 1-12.  |

## Details

This API returns win (単勝) and place (複勝) odds for horses in a single Japan Racing Association (JRA) race. Races are identified by a 16-digit race ID, a JRA web URL, or a combination of racecourse, race number, and date. The data reflects live betting pools on race day and records final odds for completed events back to 1986.

### Use cases

- Tracking real-time win and place odds movements during race day betting windows.
- Deriving market-implied win and place probabilities for algorithmic horse racing models.
- Backtesting historical wagering algorithms against final closing odds from past events.
- Populating horse race cards with current payout multipliers and jockey assignments.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/jra-go-jp/odds" \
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
  "as_of_jst": null,
  "class_ja": "オープン",
  "course_ja": "芝・左",
  "date": "2026-11-29",
  "day_number": 8,
  "direction": "left",
  "distance_m": 2400,
  "edition_ja": "第46回",
  "going": null,
  "grade": "G1",
  "meeting_number": 5,
  "name": "ジャパンカップ",
  "observed_at_ms": 1798478285558,
  "odds_status": "final",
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
      "bracket": 1,
      "horse": {
        "horse_id": "2021105521",
        "name": "ヘデントール",
        "url": "https://www.jra.go.jp/JRADB/accessU.html?CNAME=pw01dud102021105521/64"
      },
      "horse_number": 1,
      "jockey": {
        "id": "05626",
        "name": "T.マーカンド"
      },
      "place_max": 8.9,
      "place_min": 5.9,
      "scratched": false,
      "win": 46
    }
  ],
  "source": {
    "name": "JRA (Japan Racing Association)",
    "url": "https://www.jra.go.jp/JRADB/accessO.html?CNAME=pw151ou1005202605081220261129Z/1A"
  },
  "surface": "turf",
  "weather_ja": null,
  "weight_rule_ja": "定量"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `odds_status` | Status of the betting odds, showing 'final' for completed races or live status during active betting. |
| `race_id` | Unique 16-digit race identifier. |
| `observed_at_ms` | Epoch timestamp in milliseconds indicating when the odds snapshot was captured. |
| `runners[].horse_number` | Runner's saddle cloth number for the race. |
| `runners[].win` | Win payout multiplier (odds) for the horse. |
| `runners[].place_min` | Minimum place payout multiplier (複勝) for the horse. |
| `runners[].place_max` | Maximum place payout multiplier (複勝) for the horse. |
| `runners[].scratched` | Boolean flag indicating whether the horse was scratched from the race. |

### Notes

- Identify races via a 16-digit `race_id` from [jra-go-jp/race-calendar](race-calendar.md), a JRA URL, or by supplying `racecourse`, `race_number`, and `date`.
- If `date` is omitted, `racecourse` and `race_number` default to that track's next scheduled race; using `race_number` alone succeeds only when exactly one racecourse is active that day.
- Place payouts are variable pools and therefore return both a minimum (`place_min`) and maximum (`place_max`) expected payout ratio.
- Data comes from JRA horse racing and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/jra-go-jp/odds.json`](../../../catalog/models/jra-go-jp/odds.json) · Store page: https://www.sandbase.ai/model/jra-go-jp/odds
