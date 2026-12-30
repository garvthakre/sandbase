# Kaggle Competitions API: pricing, parameters and code examples

`kaggle/competitions` · data API · Kaggle · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kaggle.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kaggle%2Fcompetitions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Finding competitions, open ones, prizes and deadlines.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kaggle%2Fcompetitions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kaggle%2Fcompetitions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kaggle/competitions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kaggle/competitions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kaggle/competitions", {});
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
	result, err := c.Run(ctx, "kaggle/competitions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kaggle/competitions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page, from 1.  |
| `sort` | string |  | default is Kaggle's own order. newest and oldest go by start, teams and reward from the most, deadline from the latest deadline.  |
| `query` | string |  | Words to look for, e.g. arc prize. Leave out to list all.  |
| `status` | string |  | active is open for submissions, completed is over. Default any.  |
| `category` | string |  | Kind of competition. Community competitions are found only with this or with query.  |

## Details

This API lists and searches Kaggle competitions with metadata such as deadlines, prize rewards, submission counts, and evaluation metrics. It accepts optional filter parameters for search keywords, competition category, status, and sorting order.

### Use cases

- Finding active competitions currently open for submissions with cash prizes.
- Searching for challenges in specific domains like healthcare or real estate using text queries.
- Auditing evaluation metrics and team participation across historical competitions.
- Sorting competitions by team size or prize pool to gauge community engagement.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kaggle/competitions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Kind of competition. Community competitions are found only with this or with query. |
| `page` | number | No | Page, from 1. |
| `query` | string | No | Words to look for, e.g. arc prize. Leave out to list all. |
| `sort` | string | No | default is Kaggle's own order. newest and oldest go by start, teams and reward from the most, deadline from the latest deadline. |
| `status` | string | No | active is open for submissions, completed is over. Default any. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "competitions": [
    {
      "category": "featured",
      "competition": "passenger-screening-algorithm-challenge",
      "deadline": "2017-12-15T23:59:00Z",
      "host": "Department of Homeland Security",
      "metric": "Log Loss",
      "reward": {
        "amount": 1500000,
        "kind": "USD",
        "note": null
      },
      "starts_at": "2017-06-22T16:00:23.557Z",
      "submissions": 396,
      "subtitle": "Improve the accuracy of the Department of Homeland Security's threat recognition algorithms",
      "tags": [
        "image"
      ],
      "teams": 518,
      "title": "Passenger Screening Algorithm Challenge",
      "url": "https://www.kaggle.com/competitions/passenger-screening-algorithm-challenge"
    }
  ],
  "count": 20,
  "next_page": 2,
  "observed_at_ms": 1798475528074,
  "page": 1,
  "total": 768
}
```

### Response fields

| Field | Meaning |
|---|---|
| `competitions[].competition` | Unique slug identifier for the competition used in Kaggle URLs. |
| `competitions[].deadline` | Competition end date and time in ISO 8601 UTC format. |
| `competitions[].metric` | Scoring metric used to evaluate submissions, such as Log Loss or ZillowMAE. |
| `competitions[].reward.amount` | Total prize pool amount offered for the competition. |
| `competitions[].reward.kind` | Currency or format of the reward, such as USD. |
| `competitions[].teams` | Total number of registered teams that joined the competition. |
| `competitions[].submissions` | Total count of submissions made across all teams. |
| `competitions[].tags[]` | Topic or task tags associated with the competition dataset and problem type. |
| `total` | Total count of competitions matching the supplied query and filter parameters. |

### Notes

- Responses return up to 20 competitions per page; use the `page` parameter to navigate through additional results.
- To find community competitions, you must provide either a `query` string or set the `category` filter explicitly.
- For rules, submission file specifications, and timeline details for a specific competition slug, use [kaggle/competition](competition.md).
- Data comes from Kaggle and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kaggle/competitions.json`](../../../catalog/models/kaggle/competitions.json) · Store page: https://www.sandbase.ai/model/kaggle/competitions
