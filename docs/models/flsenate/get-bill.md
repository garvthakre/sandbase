# Florida Senate Bill Details API: pricing, parameters and code examples

`flsenate/get-bill` · data API · Florida Senate · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/florida-senate.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=flsenate%2Fget-bill#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Inspecting a specific Florida Senate bill's title, summary, and chronological bill history.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=flsenate%2Fget-bill#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=flsenate%2Fget-bill#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "flsenate/get-bill", "bill_number": "SB 2"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('flsenate/get-bill', {'bill_number': 'SB 2'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("flsenate/get-bill", {
  "bill_number": "SB 2"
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
	result, err := c.Run(ctx, "flsenate/get-bill", sandbase.Params{
		"bill_number": "SB 2",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/flsenate/get-bill` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `bill_number` | string | yes | Bill number (e.g. 2 or SB 2).  |
| `session_param` | string |  | Legislative session code (e.g. 2026, default 2026).  |

## Details

This API retrieves detailed information and chronological legislative actions for a specific Florida Senate bill. It requires a bill number and accepts an optional legislative session code. The response includes the bill title, summary text, official website link, and step-by-step action history.

### Use cases

- Tracking the current legislative status and committee referrals of a specific Florida bill.
- Displaying the official summary and title of proposed legislation on a public policy portal.
- Auditing the timeline of actions taken on a bill from filing through floor introduction.
- Enriching bill identifiers discovered via [flsenate/list-bills](list-bills.md) with full text summaries and historical event logs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/flsenate/get-bill" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"bill_number": "SB 2"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bill_number` | string | Yes | Bill number (e.g. 2 or SB 2). |
| `session_param` | string | No | Legislative session code (e.g. 2026, default 2026). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bill_number": "SB 2",
  "history": [
    {
      "action": "• Filed",
      "chamber": "Senate",
      "date": "8/1/2025"
    }
  ],
  "session": "2026",
  "summary": "Relief of the Estate of Danielle Maudsley by the Department of Highway Safety and Motor Vehicles; Providing for the relief of the Estate of Danielle Maudsley...",
  "title": "Relief of the Estate of Danielle Maudsley by the Department of Highway Safety and Motor Vehicles",
  "url": "https://www.flsenate.gov/Session/Bill/2026/2"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `bill_number` | The standardized identifier of the bill, such as 'SB 2'. |
| `session` | The four-digit legislative session year associated with the bill. |
| `title` | The formal title of the bill describing its legal purpose. |
| `summary` | A narrative overview outlining the bill's provisions and legal intent. |
| `url` | The direct URL to the bill's official page on the Florida Senate website. |
| `history[]` | An array of recorded legislative actions taken on the bill in chronological order. |
| `history[].action` | The specific legislative action or committee referral recorded for that step. |
| `history[].chamber` | The legislative body handling the action, such as 'Senate'. |
| `history[].date` | The calendar date on which the action occurred, formatted as M/D/YYYY. |

### Notes

- The 'bill_number' parameter accepts plain numbers (such as '2') or formatted strings with the chamber prefix (such as 'SB 2').
- The 'session_param' parameter defaults to '2026' if omitted.
- To find valid bill numbers and session codes to query, use [flsenate/list-bills](list-bills.md).
- Data comes from Florida Senate and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/flsenate/get-bill.json`](../../../catalog/models/flsenate/get-bill.json) · Store page: https://www.sandbase.ai/model/flsenate/get-bill
