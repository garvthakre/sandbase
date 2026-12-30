# US Senate List Roll Call Votes API: pricing, parameters and code examples

`senate/list-roll-call-votes` · data API · US Senate · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-senate.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=senate%2Flist-roll-call-votes#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Browsing or searching Senate roll-call votes (bills, nominations, cloture motions) for a specific Congress and session.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=senate%2Flist-roll-call-votes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=senate%2Flist-roll-call-votes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "senate/list-roll-call-votes", "congress": 101, "session_param": 2}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('senate/list-roll-call-votes', {'congress': 101, 'session_param': 2})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("senate/list-roll-call-votes", {
  "congress": 101,
  "session_param": 2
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
	result, err := c.Run(ctx, "senate/list-roll-call-votes", sandbase.Params{
		"congress": 101,
		"session_param": 2,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/senate/list-roll-call-votes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of votes to return (default 25, max 200).  |
| `query` | string |  | Optional case-insensitive keyword filter matching issue, question, result, or vote title.  |
| `congress` | number | yes | Congress number (e.g. 119 for the 119th Congress, 118 for the 118th).  |
| `session_param` | number | yes | Session number (1 or 2).  |

## Details

This API retrieves a list of US Senate roll-call votes for a specified Congress and session. It accepts parameters for the Congress number, session number, result limit, and an optional keyword search string. The response includes summary metadata and an array of individual votes containing titles, outcomes, and tally counts.

### Use cases

- Search for historical Senate votes on specific legislation or issues using keyword filters.
- Retrieve the full list of roll-call votes held during a specific congressional session.
- Track the passage or failure of conference reports, cloture motions, and nominations.
- Obtain vote numbers and URLs to look up individual voting records via [senate/get-roll-call-vote](get-roll-call-vote.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/senate/list-roll-call-votes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"congress": 101, "session_param": 2}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `congress` | number | Yes | Congress number (e.g. 119 for the 119th Congress, 118 for the 118th). |
| `limit` | number | No | Maximum number of votes to return (default 25, max 200). |
| `query` | string | No | Optional case-insensitive keyword filter matching issue, question, result, or vote title. |
| `session_param` | number | Yes | Session number (1 or 2). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "congress": 101,
  "congress_year": 1990,
  "query": null,
  "session": 2,
  "source_url": "https://www.senate.gov/legislative/LIS/roll_call_lists/vote_menu_101_2.xml",
  "total_matches": 326,
  "votes": [
    {
      "issue": "H.R. 5835",
      "nays": 45,
      "question": "On the Conference Report",
      "result": "Agreed to",
      "title": "H.R. 5835 Conference Report; A bill to provide for reconciliation to section 4 of the concurrent resolution on the budget for fiscal year 1991.",
      "vote_date": "27-Oct",
      "vote_number": 326,
      "vote_url": "https://www.senate.gov/legislative/LIS/roll_call_votes/vote1012/vote_101_2_00326.htm",
      "yeas": 54
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `congress` | The Congress number associated with the query, matching the input parameter. |
| `session` | The session number within the Congress (1 or 2). |
| `total_matches` | The total number of roll-call votes matching the search criteria for the given session. |
| `votes[].vote_number` | The sequential number identifying the vote within that session of Congress. |
| `votes[].issue` | The bill or measure identifier under consideration, such as 'H.R. 5835' or 'S. 566'. |
| `votes[].question` | The formal parliamentary question voted on, such as 'On the Conference Report'. |
| `votes[].result` | The outcome of the vote, such as 'Agreed to' or 'Rejected'. |
| `votes[].yeas` | The total count of affirmative 'Yea' votes cast by senators. |
| `votes[].nays` | The total count of negative 'Nay' votes cast by senators. |
| `votes[].vote_date` | The day and month the vote occurred, formatted as day-month (e.g., '27-Oct'). |

### Notes

- The `limit` parameter controls how many records are returned, defaulting to 25 with a maximum allowed value of 200.
- The optional `query` parameter provides case-insensitive filtering across the issue, question, result, and vote title fields.
- To view how specific lawmakers voted on a returned measure, pass the `vote_number` to [senate/get-roll-call-vote](get-roll-call-vote.md).
- Data comes from US Senate and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/senate/list-roll-call-votes.json`](../../../catalog/models/senate/list-roll-call-votes.json) · Store page: https://www.sandbase.ai/model/senate/list-roll-call-votes
