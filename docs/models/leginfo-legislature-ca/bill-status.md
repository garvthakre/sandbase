# California Legislative Information Bill Status API: pricing, parameters and code examples

`leginfo-legislature-ca/bill-status` · data API · California Legislative Information · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/california-legislative-information.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=leginfo-legislature-ca%2Fbill-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a bill_id and need where the bill is now, who carries it, and how it is classified.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=leginfo-legislature-ca%2Fbill-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=leginfo-legislature-ca%2Fbill-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "leginfo-legislature-ca/bill-status", "bill_id": "202520260AB2793"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('leginfo-legislature-ca/bill-status', {'bill_id': '202520260AB2793'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("leginfo-legislature-ca/bill-status", {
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
	result, err := c.Run(ctx, "leginfo-legislature-ca/bill-status", sandbase.Params{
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

Same call via the path form: `POST /v1/api/leginfo-legislature-ca/bill-status` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `bill_id` | string | yes | Site bill_id: 8-digit session year + '0' + measure type + number, e.g. 202520260AB2793 (AB 2793 of the 2025-2026 session), 202320240SB1. Returned by bill_search results. Pattern: ^[0-9]{8}0[A-Z]{2,4}[0-9]{1,5}$.  |

## Details

This endpoint returns the current status, authorship, legislative classifications, and recent activity for a California bill. It requires a single bill_id parameter that identifies the legislative session and measure number. The response provides where the bill currently resides, its latest milestone, and its last five recorded actions.

### Use cases

- Check the current location and most recent milestone of an active legislative measure.
- Identify the primary authors and coauthors carrying a specific bill.
- Determine legislative classifications such as required vote thresholds and appropriation status.
- Display a summary of the latest legislative actions on a bill tracking dashboard.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/leginfo-legislature-ca/bill-status" \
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
  "coauthors": null,
  "house_location": "Secretary of State",
  "last_milestone": {
    "date": "2026-09-20",
    "label": "Chaptered Date"
  },
  "lead_authors": "Committee on Governmental Organization (A) - (Assembly Members Blanca Rubio (Chair), Davies (Vice Chair), Berman, Carrillo, Dixon, Fong, Gallagher, Gipson, M...",
  "measure": "AB-2793",
  "measure_type": [
    "Inactive Bill - Chaptered"
  ],
  "observed_at_ms": 1798437097319,
  "principal_coauthors": null,
  "recent_actions": [
    {
      "action": "Chaptered by Secretary of State - Chapter 409, Statutes of 2026.",
      "date": "2026-09-20"
    }
  ],
  "source_url": "https://leginfo.legislature.ca.gov/faces/billStatusClient.xhtml?bill_id=202520260AB2793",
  "thirty_first_day_in_print": "2026-04-17",
  "title": "An act to amend Sections 19800 and 19812 of the Business and Professions Code, relating to gambling.",
  "topic": "California Gambling Control Commission."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `bill_id` | Unique bill identifier combining the eight-digit session year, a zero, and the measure code. |
| `house_location` | Current location of the bill within the legislature or executive branch. |
| `last_milestone.label` | Description of the latest major legislative milestone recorded for the bill. |
| `last_milestone.date` | Date the last milestone occurred, formatted as YYYY-MM-DD. |
| `lead_authors` | Name of the primary legislator or committee authoring the bill. |
| `measure_type[]` | Procedural classification tags and voting requirements assigned to the measure. |
| `recent_actions[].action` | Text description of an official action taken on the measure. |
| `recent_actions[].date` | Date of the recorded action, formatted as YYYY-MM-DD. |
| `topic` | Short subject description indicating the policy focus of the bill. |

### Notes

- The bill_id must match the pattern ^[0-9]{8}0[A-Z]{2,4}[0-9]{1,5}$ (e.g., 202520260AB2793), which can be discovered using [leginfo-legislature-ca/bill-search](bill-search.md).
- The recent_actions list includes up to five recent steps; for the full legislative timeline, query [leginfo-legislature-ca/bill-history](bill-history.md).
- Optional authorship fields such as coauthors and principal_coauthors return null when no additional sponsors are listed.
- Data comes from California Legislative Information and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/leginfo-legislature-ca/bill-status.json`](../../../catalog/models/leginfo-legislature-ca/bill-status.json) · Store page: https://www.sandbase.ai/model/leginfo-legislature-ca/bill-status
