# California Legislative Information Bill History API: pricing, parameters and code examples

`leginfo-legislature-ca/bill-history` · data API · California Legislative Information · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/california-legislative-information.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=leginfo-legislature-ca%2Fbill-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a bill_id and need the full procedural history rather than the last five actions bill_status returns.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=leginfo-legislature-ca%2Fbill-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=leginfo-legislature-ca%2Fbill-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "leginfo-legislature-ca/bill-history", "bill_id": "202520260AB2793"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('leginfo-legislature-ca/bill-history', {'bill_id': '202520260AB2793'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("leginfo-legislature-ca/bill-history", {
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
	result, err := c.Run(ctx, "leginfo-legislature-ca/bill-history", sandbase.Params{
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

Same call via the path form: `POST /v1/api/leginfo-legislature-ca/bill-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `bill_id` | string | yes | Site bill_id: 8-digit session year + '0' + measure type + number, e.g. 202520260AB2793 (AB 2793 of the 2025-2026 session), 202320240SB1. Returned by bill_search results. Pattern: ^[0-9]{8}0[A-Z]{2,4}[0-9]{1,5}$.  |

## Details

This API returns the full procedural history of a California legislative measure, listing every recorded action in reverse chronological order. It requires a single `bill_id` parameter combining the legislative session, measure type, and bill number.

### Use cases

- Auditing the complete chronological timeline of a bill from introduction through final disposition.
- Checking specific historical milestones, such as committee referral dates or amendment adoptions.
- Confirming executive actions, including the exact date a bill was enrolled, presented, or chaptered.
- Displaying comprehensive bill activity logs in legislative monitoring dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/leginfo-legislature-ca/bill-history" \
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
  "actions": [
    {
      "action": "Chaptered by Secretary of State - Chapter 409, Statutes of 2026.",
      "date": "2026-09-20"
    }
  ],
  "bill_id": "202520260AB2793",
  "measure": "AB-2793",
  "observed_at_ms": 1798437097009,
  "source_url": "https://leginfo.legislature.ca.gov/faces/billHistoryClient.xhtml?bill_id=202520260AB2793"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `actions[]` | List of all recorded procedural actions taken on the bill, sorted from newest to oldest. |
| `actions[].action` | Text description of the legislative event or procedural action. |
| `actions[].date` | Calendar date on which the action occurred, formatted as YYYY-MM-DD. |
| `bill_id` | Unique site identifier for the bill, such as 202520260AB2793. |
| `measure` | Standard short measure designation, formatted with a hyphen (for example, AB-2793). |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the bill history was fetched. |
| `source_url` | Direct URL to the official California Legislative Information bill history page. |

### Notes

- The `bill_id` parameter requires an 8-digit session year, followed by '0', the measure type letters, and the bill number; these IDs can be retrieved via [leginfo-legislature-ca/bill-search](bill-search.md).
- This endpoint returns the complete procedural log; if you only need the five most recent actions, use [leginfo-legislature-ca/bill-status](bill-status.md).
- Actions are delivered as a complete, unpaginated array.
- Data comes from California Legislative Information and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/leginfo-legislature-ca/bill-history.json`](../../../catalog/models/leginfo-legislature-ca/bill-history.json) · Store page: https://www.sandbase.ai/model/leginfo-legislature-ca/bill-history
