# Sleeper League API: pricing, parameters and code examples

`sleeper/league` · data API · Sleeper · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sleeper.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sleeper%2Fleague#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Learn a league's lineup slots and scoring before advising on it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sleeper%2Fleague#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sleeper%2Fleague#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sleeper/league", "league_id": "1383225688680583168"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sleeper/league', {'league_id': '1383225688680583168'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sleeper/league", {
  "league_id": "1383225688680583168"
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
	result, err := c.Run(ctx, "sleeper/league", sandbase.Params{
		"league_id": "1383225688680583168",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sleeper/league` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `league_id` | string | yes | Sleeper league id (digits), from a sleeper.com/leagues/<id> URL or the Sleeper app. Pattern: ^[0-9]{6,20}$.  |

## Details

Returns configuration, rules, and status details for a single public Sleeper NFL league. It requires a numeric Sleeper league ID string. The response includes roster position slots, custom scoring values, and operational settings covering waivers, trades, and playoffs.

### Use cases

- Check starting roster positions and bench rules before calculating fantasy lineup recommendations.
- Parse point values for custom rules like tight end premium or yardage bonuses to model player projections.
- Verify the league's trade deadline, waiver budget, and review periods for fantasy management tools.
- Confirm the league's current status and season year prior to fetching weekly matchups.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sleeper/league" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"league_id": "1383225688680583168"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `league_id` | string | Yes | Sleeper league id (digits), from a sleeper.com/leagues/<id> URL or the Sleeper app. Pattern: ^[0-9]{6,20}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "draft_id": "1383225689943048192",
  "league_id": "1383225688680583168",
  "name": "#SFB16 - Forza",
  "observed_at_ms": 1798475953039,
  "previous_league_id": null,
  "roster_positions": [
    "FLEX"
  ],
  "scoring_settings": {
    "blk_kick": 0,
    "bonus_fd_te": 1,
    "bonus_fd_wr": 0,
    "bonus_pass_yd_300": 10,
    "bonus_pass_yd_400": 20,
    "bonus_rec_rb": 0,
    "bonus_rec_te": 1,
    "bonus_rec_wr": 0,
    "bonus_rec_yd_100": 0,
    "bonus_rec_yd_200": 0,
    "bonus_rush_rec_yd_100": 10,
    "bonus_rush_rec_yd_200": 20,
    "bonus_rush_yd_100": 0,
    "bonus_rush_yd_200": 0,
    "bonus_sack_2p": 0,
    "bonus_tkl_10p": 0,
    "def_st_ff": 0,
    "def_st_fum_rec": 0,
    "def_st_td": 6,
    "def_td": 0,
    "ff": 0,
    "fgm_0_19": 0,
    "fgm_20_29": 0,
    "fgm_30_39": 0,
    "fgm_40_49": 0,
    "fgm_50p": 0,
    "fgm_yds": 0,
    "fgmiss": 0,
    "fum": 0,
    "fum_lost": 0,
    "fum_rec": 0,
    "fum_rec_td": 6,
    "int": 0,
    "kr_yd": 0,
    "pass_2pt": 2,
    "pass_cmp": 0,
    "pass_cmp_40p": 10,
    "pass_fd": 0,
    "pass_int": 0,
    "pass_td": 6
  },
  "season": "2026",
  "season_type": "regular",
  "settings": {
    "bench_lock": 1,
    "best_ball": 0,
    "capacity_override": 0,
    "commissioner_direct_invite": 0,
    "daily_waivers": 1,
    "daily_waivers_days": 5888,
    "daily_waivers_hour": 8,
    "daily_waivers_last_ran": 28,
    "disable_adds": 0,
    "disable_trades": 0,
    "draft_rounds": 3,
    "faab_suggestions": 0,
    "last_report": 15,
    "last_scored_leg": 15,
    "league_average_match": 1,
    "leg": 16,
    "max_keepers": 1,
    "max_subs": 0,
    "num_teams": 12,
    "offseason_adds": 0,
    "pick_trading": 0,
    "playoff_round_type": 0,
    "playoff_seed_type": 0,
    "playoff_teams": 6,
    "playoff_type": 0,
    "playoff_week_start": 0,
    "reserve_allow_cov": 0,
    "reserve_allow_dnr": 0,
    "reserve_allow_doubtful": 0,
    "reserve_allow_na": 0,
    "reserve_allow_out": 0,
    "reserve_allow_sus": 0,
    "reserve_slots": 0,
    "start_week": 1,
    "sub_lock_if_starter_active": 0,
    "sub_start_time_eligibility": 0,
    "taxi_allow_vets": 0,
    "taxi_deadline": 0,
    "taxi_slots": 0,
    "taxi_years": 0
  },
  "status": "in_season",
  "total_rosters": 12
}
```

### Response fields

| Field | Meaning |
|---|---|
| `league_id` | Unique numeric string identifier for the Sleeper league. |
| `name` | Display name of the league as configured by the commissioner. |
| `season` | NFL season year associated with this league, formatted as a four-digit string. |
| `status` | Current lifecycle status of the league, such as 'in_season'. |
| `total_rosters` | Total count of team rosters registered in the league. |
| `roster_positions[]` | Ordered list of starting lineup slot designations and bench positions, such as 'FLEX'. |
| `scoring_settings.pass_td` | Points awarded per passing touchdown. |
| `scoring_settings.rec` | Points awarded per reception (PPR value). |
| `settings.num_teams` | Configured maximum number of teams in the league. |
| `settings.waiver_budget` | Total Free Agent Acquisition Budget (FAAB) allocated to each team for waiver bids. |

### Notes

- The 'league_id' parameter must consist of 6 to 20 digits, matching the ID found in Sleeper league URLs.
- If the provided league ID does not exist or cannot be found, the API returns a 'not_found' error.
- To view the teams and players participating in this league, call [sleeper/league-rosters](league-rosters.md) or [sleeper/league-users](league-users.md).
- Data comes from Sleeper and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sleeper/league.json`](../../../catalog/models/sleeper/league.json) · Store page: https://www.sandbase.ai/model/sleeper/league
