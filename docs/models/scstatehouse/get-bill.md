# South Carolina General Assembly Bill Details API: pricing, parameters and code examples

`scstatehouse/get-bill` · data API · South Carolina General Assembly · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/south-carolina-general-assembly.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=scstatehouse%2Fget-bill#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Get South Carolina legislative bill details, sponsors, action counts, and full-text links by providing a session identifier and bill number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=scstatehouse%2Fget-bill#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=scstatehouse%2Fget-bill#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "scstatehouse/get-bill", "bill_number": "1", "session_param": "126"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('scstatehouse/get-bill', {'bill_number': '1', 'session_param': '126'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("scstatehouse/get-bill", {
  "bill_number": "1",
  "session_param": "126"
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
	result, err := c.Run(ctx, "scstatehouse/get-bill", sandbase.Params{
		"bill_number": "1",
		"session_param": "126",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/scstatehouse/get-bill` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `bill_number` | string | yes | Numeric bill number (e.g. '1' for Senate Bill 1, '3001' for House Bill 3001).  |
| `session_param` | string | yes | Legislative session number (e.g. '126' for 2025-2026).  |

## Details

This API retrieves metadata, summary descriptions, sponsor details, action counts, and full-text URLs for a specific South Carolina General Assembly bill. It requires a legislative session identifier and a bill number as input parameters.

### Use cases

- Retrieving the official state house link to a bill's full HTML text.
- Checking the current action count, vote count, and latest action date for legislative tracking.
- Displaying the primary sponsor and subject summary of a proposed bill.
- Checking whether a bill has been assigned to a committee or passed into an act.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/scstatehouse/get-bill" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"bill_number": "1", "session_param": "126"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bill_number` | string | Yes | Numeric bill number (e.g. '1' for Senate Bill 1, '3001' for House Bill 3001). |
| `session_param` | string | Yes | Legislative session number (e.g. '126' for 2025-2026). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "act_number": null,
  "actions_count": 1,
  "bill_number": "1",
  "chamber": "S",
  "first_action_date": "2024-12-04 00:00:00",
  "fiscal_impact_url": null,
  "fulltext_url": "https://www.scstatehouse.gov/sess126_2025-2026/bills/1.htm",
  "in_committee": null,
  "key": "1260001",
  "last_action_date": "2024-12-04 00:00:00",
  "session": "126",
  "sponsor_text": "Massey",
  "status": null,
  "summary": "Senate Rules of Procedure",
  "title": "A SENATE RESOLUTION TO ADOPT THE RULES OF PROCEDURE FOR THE SENATE AS PROVIDED IN ARTICLE III, SECTION 12 OF THE CONSTITUTION OF SOUTH CAROLINA, 1895.",
  "url": "https://rest.scstatehouse.gov/bills/126/1",
  "votes_count": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `bill_number` | The numeric bill identifier within the session as a string. |
| `chamber` | The chamber where the bill originated, such as 'S' for Senate. |
| `title` | The complete formal title of the bill as introduced. |
| `summary` | A brief summary of the bill's topic or purpose. |
| `sponsor_text` | The primary sponsor or sponsors associated with the legislation. |
| `fulltext_url` | The direct URL to the bill text hosted on scstatehouse.gov. |
| `actions_count` | The total integer count of recorded legislative actions taken on the bill. |
| `votes_count` | The total integer count of recorded votes on the bill. |
| `last_action_date` | The timestamp of the most recent legislative action in 'YYYY-MM-DD HH:MM:SS' format. |

### Notes

- Both bill_number and session_param must be supplied as strings (e.g., '1' and '126').
- Valid session IDs can be found by querying [scstatehouse/list-sessions](list-sessions.md).
- Fields such as act_number, in_committee, fiscal_impact_url, and status return null when not applicable to the bill's current stage.
- Data comes from South Carolina General Assembly and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/scstatehouse/get-bill.json`](../../../catalog/models/scstatehouse/get-bill.json) · Store page: https://www.sandbase.ai/model/scstatehouse/get-bill
