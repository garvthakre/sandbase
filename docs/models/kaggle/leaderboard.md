# Kaggle Leaderboard API: pricing, parameters and code examples

`kaggle/leaderboard` · data API · Kaggle · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kaggle.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kaggle%2Fleaderboard#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Who won, team ranks and scores, and finding teams' solution reports with their ranks.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kaggle%2Fleaderboard#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kaggle%2Fleaderboard#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kaggle/leaderboard", "competition": "passenger-screening-algorithm-challenge"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kaggle/leaderboard', {'competition': 'passenger-screening-algorithm-challenge'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kaggle/leaderboard", {
  "competition": "passenger-screening-algorithm-challenge"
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
	result, err := c.Run(ctx, "kaggle/leaderboard", sandbase.Params{
		"competition": "passenger-screening-algorithm-challenge",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kaggle/leaderboard` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Address of the competition.  |
| `page` | number |  | Page, from 1.  |
| `board` | string |  | private is the final result, public the one shown while a competition runs. Default is private when there is one, else public.  |
| `competition` | string |  | The competition's name, as in its address, e.g. titanic. Give this or url.  |
| `with_writeup` | boolean |  | true keeps only teams with a published solution report-up. Default false.  |

## Details

This API retrieves the leaderboard rankings, scores, and team details for a specified Kaggle competition. It requires either the competition slug name or its full URL, with optional parameters to switch between public or private leaderboards and filter by teams with published writeups. Results are returned in paginated sets of up to 50 teams.

### Use cases

- Identify top-ranking teams and winning scores from completed Kaggle competitions.
- Compare team performance shifts between public test evaluations and final private standings.
- Locate solution writeup URLs posted by high-ranking participants.
- Track member tiers and submission counts across participating teams.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kaggle/leaderboard" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"competition": "passenger-screening-algorithm-challenge"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `board` | string | No | private is the final result, public the one shown while a competition runs. Default is private when there is one, else public. |
| `competition` | string | No | The competition's name, as in its address, e.g. titanic. Give this or url. |
| `page` | number | No | Page, from 1. |
| `url` | string | No | Address of the competition. |
| `with_writeup` | boolean | No | true keeps only teams with a published solution report-up. Default false. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "board": "private",
  "competition": "passenger-screening-algorithm-challenge",
  "count": 50,
  "entries": [
    {
      "in_the_money": true,
      "is_benchmark": false,
      "last_submission_at": "2017-12-15T20:23:24.243333300Z",
      "medal": "gold",
      "members": [
        {
          "name": "idle_speculation",
          "tier": "grandmaster",
          "username": "speculation"
        }
      ],
      "private": {
        "rank": 1,
        "score": "0.02417"
      },
      "public": {
        "rank": 135,
        "score": "0.00000"
      },
      "rank": 1,
      "score": "0.02417",
      "submissions": 2,
      "team": "idle_speculation",
      "writeup_url": null
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798478165994,
  "page": 1,
  "total": 149
}
```

### Response fields

| Field | Meaning |
|---|---|
| `board` | The leaderboard type evaluated in the response, such as 'private' for final results or 'public' for running scores. |
| `entries[].rank` | The overall placement position of the team on the selected leaderboard, starting from 1. |
| `entries[].score` | The evaluation metric score achieved by the team's best submission as a numeric string. |
| `entries[].medal` | The medal awarded to the team, such as 'gold', 'silver', or 'bronze'. |
| `entries[].members[].username` | The Kaggle handle of an individual member on the team. |
| `entries[].members[].tier` | The Kaggle performance tier of the team member, such as 'expert' or 'grandmaster'. |
| `entries[].private.score` | The score achieved by the team on the private evaluation dataset. |
| `entries[].public.rank` | The team's rank position on the public leaderboard prior to final competition evaluation. |
| `entries[].writeup_url` | The web address pointing to the team's published post-competition solution writeup, or null if none was provided. |
| `total` | The total number of teams listed on the competition's leaderboard. |

### Notes

- Identify the target competition by providing either the `competition` slug or the full `url` parameter.
- Results are paginated at 50 entries per page, with `next_page` indicating the subsequent page number or null when at the end.
- Set `with_writeup` to true to filter results down to only teams that published solution reports, which can be further inspected with [kaggle/writeup](writeup.md).
- Metadata and general details about the contest itself can be retrieved using [kaggle/competition](competition.md).
- Data comes from Kaggle and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kaggle/leaderboard.json`](../../../catalog/models/kaggle/leaderboard.json) · Store page: https://www.sandbase.ai/model/kaggle/leaderboard
