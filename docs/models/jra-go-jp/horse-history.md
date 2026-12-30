# JRA horse racing Horse History API: pricing, parameters and code examples

`jra-go-jp/horse-history` · data API · JRA horse racing · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/jra-horse-racing.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=jra-go-jp%2Fhorse-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For a JRA horse's form or career by its 10-digit horse_id (from race_card or results) or a jra.go.jp horse page URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=jra-go-jp%2Fhorse-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=jra-go-jp%2Fhorse-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "jra-go-jp/horse-history", "horse_id": "2012102013"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('jra-go-jp/horse-history', {'horse_id': '2012102013'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("jra-go-jp/horse-history", {
  "horse_id": "2012102013"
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
	result, err := c.Run(ctx, "jra-go-jp/horse-history", sandbase.Params{
		"horse_id": "2012102013",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/jra-go-jp/horse-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A jra.go.jp horse page (accessU.html?CNAME=pw01dud...). Pattern: ^https?://(www\.)?jra\.go\.jp/JRADB/accessU\.html.+.  |
| `horse_id` | string |  | 10-digit JRA horse id, e.g. 2012102013. Pattern: ^[0-9]{10}$.  |

## Details

This API returns the biographical profile, pedigree, earnings, and full race record of a Japan Racing Association (JRA) registered horse. It accepts either a 10-digit JRA horse ID or a direct jra.go.jp horse profile URL. Data includes lineage IDs, connections, prize money breakdowns, and individual race performance metrics.

### Use cases

- Look up past finishing times and track conditions for a specific horse before an upcoming race.
- Trace three-generation maternal and paternal lineage using JRA horse identifiers.
- Calculate total career earnings across JRA flat races, steeplechases, and NAR appearances.
- Track historical weight carried and body weight changes across a horse's career starts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/jra-go-jp/horse-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"horse_id": "2012102013"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `horse_id` | string | No | 10-digit JRA horse id, e.g. 2012102013. Pattern: ^[0-9]{10}$. |
| `url` | string | No | A jra.go.jp horse page (accessU.html?CNAME=pw01dud...). Pattern: ^https?://(www\.)?jra\.go\.jp/JRADB/accessU\.html.+. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "active": false,
  "age": 6,
  "birth_date": "2012-03-10",
  "birthplace_ja": "日高町",
  "breeder": "ヤナガワ牧場",
  "coat_ja": "鹿毛",
  "country": "JPN",
  "dam": {
    "horse_id": "2005106935",
    "name": "シュガーハート"
  },
  "dam_dam": {
    "horse_id": "1990104600",
    "name": "オトメゴコロ"
  },
  "dam_sire": {
    "horse_id": "1989108341",
    "name": "サクラバクシンオー"
  },
  "horse_id": "2012102013",
  "name": "キタサンブラック",
  "name_en": "Kitasan Black",
  "name_meaning_ja": "冠名+父名の一部",
  "observed_at_ms": 1798478280681,
  "owner": "(株)大野商事",
  "prize_money": {
    "added_money_yen": 63643000,
    "earned_flat_yen": 706250000,
    "earned_jump_yen": 0,
    "nar_yen": 0,
    "overseas_yen": 0,
    "total_yen": 1876843000
  },
  "retired_on": "2018-01-08",
  "runs": [
    {
      "body_weight_kg": 540,
      "date": "2017-12-24",
      "distance_m": 2500,
      "field_size": 16,
      "finish_position": 1,
      "going": {
        "en": "good",
        "ja": "良"
      },
      "grade": "G1",
      "jockey": "武 豊",
      "place_ja": "1",
      "popularity": 1,
      "race_id": "2017122406050811",
      "race_name": "有馬記念",
      "racecourse_ja": "中山",
      "rating": null,
      "surface": "turf",
      "time": "2:33.6",
      "weight_carried_kg": 57,
      "winner_or_runner_up": "クイーンズリング"
    }
  ],
  "sex": {
    "en": "colt_or_horse",
    "ja": "牡"
  },
  "sire": {
    "horse_id": "2001103312",
    "name": "ブラックタイド"
  },
  "source": {
    "name": "JRA (Japan Racing Association)",
    "url": "https://www.jra.go.jp/JRADB/accessU.html?CNAME=pw01dud002012102013/B2"
  },
  "trainer": {
    "id": "01110",
    "name": "清水 久詞",
    "stable_ja": "栗東"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `horse_id` | The unique 10-digit numerical identifier assigned to the horse by the JRA. |
| `active` | Boolean flag indicating whether the horse is currently active in racing or retired. |
| `prize_money.total_yen` | Total lifetime earnings accrued by the horse across all jurisdictions, expressed in Japanese Yen. |
| `sire.horse_id` | The 10-digit JRA identifier for the horse's sire. |
| `runs[].race_id` | Unique 16-digit identifier for the specific race entry. |
| `runs[].finish_position` | The horse's final finishing order in the race as an integer. |
| `runs[].distance_m` | The race distance measured in meters. |
| `runs[].time` | The finishing time recorded for the horse formatted as minutes:seconds.tenths. |
| `runs[].body_weight_kg` | The horse's declared body weight on race day in kilograms. |

### Notes

- Input requires either a 10-digit `horse_id` matching `^[0-9]{10}$` or a valid jra.go.jp profile `url`.
- Horse IDs can be obtained from race participant lists in jra-go-jp/race-card or past performance summaries in [jra-go-jp/results](results.md).
- Horses that have exclusively raced in local regional racing (NAR) without a JRA registration are not indexed.
- Data comes from JRA horse racing and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/jra-go-jp/horse-history.json`](../../../catalog/models/jra-go-jp/horse-history.json) · Store page: https://www.sandbase.ai/model/jra-go-jp/horse-history
