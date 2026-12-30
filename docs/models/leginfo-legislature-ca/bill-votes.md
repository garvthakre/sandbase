# California Legislative Information Bill Votes API: pricing, parameters and code examples

`leginfo-legislature-ca/bill-votes` · data API · California Legislative Information · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/california-legislative-information.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=leginfo-legislature-ca%2Fbill-votes#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a bill_id and need who voted how.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=leginfo-legislature-ca%2Fbill-votes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=leginfo-legislature-ca%2Fbill-votes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "leginfo-legislature-ca/bill-votes", "bill_id": "202520260AB2793"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('leginfo-legislature-ca/bill-votes', {'bill_id': '202520260AB2793'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("leginfo-legislature-ca/bill-votes", {
  "bill_id": "202520260AB2793"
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
	result, err := c.Run(ctx, "leginfo-legislature-ca/bill-votes", sandbase.Params{
		"bill_id": "202520260AB2793",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/leginfo-legislature-ca/bill-votes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `bill_id` | string | yes | Site bill_id: 8-digit session year + '0' + measure type + number, e.g. 202520260AB2793 (AB 2793 of the 2025-2026 session), 202320240SB1. Returned by bill_search results. Pattern: ^[0-9]{8}0[A-Z]{2,4}[0-9]{1,5}$.  |

## Details

This API retrieves recorded roll-call votes for a specific California legislative bill using its unique bill identifier. It returns voting events with details including the motion text, date, chamber or committee location, result, tally counts, and member names categorized by their vote. Bills with no recorded votes return an empty list.

### Use cases

- Track how specific California legislators voted on key policy measures across committee and floor sessions.
- Display roll-call vote tallies and outcomes on legislative monitoring dashboards.
- Audit vote participation rates by inspecting members listed under not voting (NVR) for specific motions.
- Verify whether a bill passed or failed at each stage of the legislative process.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/leginfo-legislature-ca/bill-votes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"bill_id": "202520260AB2793"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bill_id` | string | Yes | Site bill_id: 8-digit session year + '0' + measure type + number, e.g. 202520260AB2793 (AB 2793 of the 2025-2026 session), 202320240SB1. Returned by bill_search results. Pattern: ^[0-9]{8}0[A-Z]{2,4}[0-9]{1,5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bill_id": "202520260AB2793",
  "measure": "AB-2793",
  "observed_at_ms": 1798437098885,
  "source_url": "https://leginfo.legislature.ca.gov/faces/billVotesClient.xhtml?bill_id=202520260AB2793",
  "votes": [
    {
      "ayes": [
        "Allen"
      ],
      "ayes_count": 40,
      "date": "2026-08-30",
      "location": "Senate Floor",
      "motion": "Assembly 3rd Reading AB2793 G.O. (Blanca Rubio)",
      "noes": [],
      "noes_count": 0,
      "nvr": [],
      "nvr_count": 0,
      "result": "PASS"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `bill_id` | The unique legislative session and measure identifier, such as 202520260AB2793. |
| `measure` | The formatted bill number including chamber and sequence, such as AB-2793. |
| `votes[]` | A list of roll-call vote events recorded for the specified bill. |
| `votes[].date` | The calendar date of the vote formatted as YYYY-MM-DD. |
| `votes[].location` | The committee or chamber floor where the vote occurred, such as Senate Floor or Assembly Floor. |
| `votes[].motion` | The formal text of the motion being voted upon. |
| `votes[].result` | The outcome of the vote, such as PASS or FAIL. |
| `votes[].ayes` | An array of legislator surnames who voted in favor of the motion. |
| `votes[].ayes_count` | The total number of affirmative votes cast for the motion. |
| `votes[].nvr` | An array of legislator surnames who were recorded as not voting. |

### Notes

- The bill_id parameter must match the pattern of an 8-digit session year, a zero, a 2- to 4-letter measure prefix, and a 1- to 5-digit number (for example, 202520260AB2793).
- You can retrieve valid bill identifiers using [leginfo-legislature-ca/bill-search](bill-search.md).
- If a bill has not yet undergone any roll-call votes, the votes array is returned empty.
- Data comes from California Legislative Information and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/leginfo-legislature-ca/bill-votes.json`](../../../catalog/models/leginfo-legislature-ca/bill-votes.json) · Store page: https://www.sandbase.ai/model/leginfo-legislature-ca/bill-votes
