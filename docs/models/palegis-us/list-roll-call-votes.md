# Pennsylvania General Assembly List Roll Call Votes API: pricing, parameters and code examples

`palegis-us/list-roll-call-votes` · data API · Pennsylvania General Assembly · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pennsylvania-general-assembly.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=palegis-us%2Flist-roll-call-votes#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Tracking recent Pennsylvania House or Senate floor roll call votes and tallies.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=palegis-us%2Flist-roll-call-votes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=palegis-us%2Flist-roll-call-votes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "palegis-us/list-roll-call-votes"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('palegis-us/list-roll-call-votes', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("palegis-us/list-roll-call-votes", {});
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
	result, err := c.Run(ctx, "palegis-us/list-roll-call-votes", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/palegis-us/list-roll-call-votes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum roll call votes to return (default 25).  |
| `query` | string |  | Optional case-insensitive filter on vote title or tally description.  |
| `chamber` | string |  | Legislative chamber ('house' or 'senate', default 'house').  |

## Details

This API returns recent floor roll call votes, vote tallies, and summary links from the Pennsylvania General Assembly. Requests can specify either the House or Senate, limit the number of returned records, and filter by keywords in the vote title or tally description. If no parameters are provided, the API defaults to the latest 25 House roll call votes.

### Use cases

- Tracking floor vote outcomes and pass/fail margins for specific Pennsylvania bills.
- Alerting government affairs teams when a chamber conducts a floor vote or master roll call.
- Collecting yea, nay, and absence counts for legislative scorecards and member voting records.
- Connecting floor vote events to official roll call summary pages on palegis.us.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/palegis-us/list-roll-call-votes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `chamber` | string | No | Legislative chamber ('house' or 'senate', default 'house'). |
| `limit` | number | No | Maximum roll call votes to return (default 25). |
| `query` | string | No | Optional case-insensitive filter on vote title or tally description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chamber": "house",
  "items": [
    {
      "pub_date": "Tue, 10 Nov 2026 16:14:23 GMT",
      "summary": "202 YEAS *** 0 NAYS *** 1 LVE *** 0 N/V",
      "title": "Tuesday, November 10, 2026 - MASTER ROLL CALL",
      "url": "https://www.palegis.us/house/roll-calls/summary?sessYr=2025&sessInd=0&rcNum=1624"
    }
  ],
  "returned": 25,
  "total": 305,
  "url": "https://www.palegis.us/house/rss/session/votes"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `chamber` | The legislative chamber queried, either 'house' or 'senate'. |
| `items[]` | A list of individual roll call vote records. |
| `items[].pub_date` | The publication date and time of the roll call record in RFC 2822 format. |
| `items[].summary` | A text summary of vote counts, including yeas, nays, leaves (LVE), and not voting (N/V). |
| `items[].title` | The date and description of the vote, such as a bill number, resolution, or procedural motion. |
| `items[].url` | The direct URL to the official roll call summary page for detailed individual member votes. |
| `returned` | The number of roll call vote items included in the response. |
| `total` | The total number of roll call vote items available in the source feed. |
| `url` | The official feed URL used to retrieve the vote data for the specified chamber. |

### Notes

- The `chamber` parameter accepts either 'house' (default) or 'senate'.
- The `limit` parameter defines the maximum number of items returned and defaults to 25.
- The `query` parameter performs an optional case-insensitive text search against vote titles and summaries.
- To view full text and details for voted legislation, cross-reference bill identifiers with [palegis-us/get-bill](get-bill.md).
- Data comes from Pennsylvania General Assembly and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/palegis-us/list-roll-call-votes.json`](../../../catalog/models/palegis-us/list-roll-call-votes.json) · Store page: https://www.sandbase.ai/model/palegis-us/list-roll-call-votes
