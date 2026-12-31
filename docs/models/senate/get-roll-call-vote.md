# US Senate Roll Call Vote Details API: pricing, parameters and code examples

`senate/get-roll-call-vote` · data API · US Senate · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-senate.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=senate%2Fget-roll-call-vote#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Inspecting how individual US Senators voted on a specific roll-call vote, along with bill/document details and official vote tallies.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=senate%2Fget-roll-call-vote#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=senate%2Fget-roll-call-vote#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "senate/get-roll-call-vote", "congress": 119, "session_param": 1, "vote_number": 1}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('senate/get-roll-call-vote', {'congress': 119, 'session_param': 1, 'vote_number': 1})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("senate/get-roll-call-vote", {
  "congress": 119,
  "session_param": 1,
  "vote_number": 1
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
	result, err := c.Run(ctx, "senate/get-roll-call-vote", sandbase.Params{
		"congress": 119,
		"session_param": 1,
		"vote_number": 1,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/senate/get-roll-call-vote` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `party` | string |  | Optional party filter for the returned member vote positions.  |
| `state` | string |  | Optional 2-letter state code filter for the returned member vote positions.  |
| `congress` | number | yes | Congress number (e.g. 119).  |
| `vote_number` | number | yes | Roll-call vote number within the session (e.g. 1).  |
| `session_param` | number | yes | Session number (1 or 2).  |

## Details

This API returns the official results and member-by-member voting records for a specific US Senate roll-call vote. It requires the Congress number, session number, and vote number to identify the vote. Optional parameters allow filtering the returned list of senators by party affiliation and state.

### Use cases

- Auditing how individual senators or state delegations voted on a specific legislative measure.
- Displaying official vote tallies and passage requirements on legislative tracking dashboards.
- Analyzing party unity and cross-party voting patterns on cloture and procedural motions.
- Verifying the official outcome and question text associated with a particular Senate vote number.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/senate/get-roll-call-vote" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"congress": 119, "session_param": 1, "vote_number": 1}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `congress` | number | Yes | Congress number (e.g. 119). |
| `party` | string | No | Optional party filter for the returned member vote positions. |
| `session_param` | number | Yes | Session number (1 or 2). |
| `state` | string | No | Optional 2-letter state code filter for the returned member vote positions. |
| `vote_number` | number | Yes | Roll-call vote number within the session (e.g. 1). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "absent": 6,
  "congress": 119,
  "congress_year": 2025,
  "document_name": "S. 5",
  "document_title": "A bill to require the Secretary of Homeland Security to take into custody aliens who have been charged in the United States with theft, and for other purposes.",
  "majority_requirement": "3/5",
  "members": [
    {
      "first_name": "Angela",
      "last_name": "Alsobrooks",
      "lis_member_id": "S428",
      "member_full": "Alsobrooks (D-MD)",
      "party": "D",
      "state": "MD",
      "vote_cast": "Yea"
    }
  ],
  "nays": 9,
  "present": null,
  "question": "On Cloture on the Motion to Proceed",
  "session": 1,
  "source_url": "https://www.senate.gov/legislative/LIS/roll_call_votes/vote1191/vote_119_1_00001.xml",
  "vote_date": "January 9, 2025, 02:54 PM",
  "vote_number": 1,
  "vote_result": "Cloture on the Motion to Proceed Agreed to",
  "vote_result_text": "Cloture on the Motion to Proceed Agreed to (84-9, 3/5 majority required)",
  "vote_title": "Motion to Invoke Cloture: Motion to Proceed to S. 5",
  "yeas": 84
}
```

### Response fields

| Field | Meaning |
|---|---|
| `document_name` | Official identifier for the bill, nomination, or document tied to the vote, such as 'S. 5'. |
| `majority_requirement` | Vote threshold required for passage or approval, such as '3/5'. |
| `yeas` | Total count of affirmative votes cast. |
| `nays` | Total count of negative votes cast. |
| `absent` | Total number of senators who did not vote. |
| `vote_result` | Final status of the vote, stating whether the measure or motion was agreed to or rejected. |
| `vote_date` | Date and timestamp when the vote concluded, formatted as Month Day, Year, HH:MM AM/PM. |
| `members[].lis_member_id` | Unique Legislative Information System identifier for the voting senator. |
| `members[].vote_cast` | The specific vote cast by the senator, such as 'Yea' or 'Nay'. |

### Notes

- The `session_param` parameter must be set to `1` or `2` for the corresponding legislative session.
- The `state` filter expects a standard two-letter postal abbreviation (e.g., 'MD' or 'IN').
- To find valid vote numbers for a given Congress and session, refer to [senate/list-roll-call-votes](list-roll-call-votes.md).
- Data comes from US Senate and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/senate/get-roll-call-vote.json`](../../../catalog/models/senate/get-roll-call-vote.json) · Store page: https://www.sandbase.ai/model/senate/get-roll-call-vote
