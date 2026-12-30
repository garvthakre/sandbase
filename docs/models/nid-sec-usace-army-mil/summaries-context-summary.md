# USACE National Inventory of Dams Summaries Context Summary API: pricing, parameters and code examples

`nid-sec-usace-army-mil/summaries-context-summary` · data API · USACE National Inventory of Dams · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/usace-national-inventory-of-dams.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nid-sec-usace-army-mil%2Fsummaries-context-summary#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Get high-level dam counts, hazard percentages, and ownership breakdowns for a US state (context_type: state) or the entire United States (context_type: nation, context_key: usa).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nid-sec-usace-army-mil%2Fsummaries-context-summary#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nid-sec-usace-army-mil%2Fsummaries-context-summary#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nid-sec-usace-army-mil/summaries-context-summary", "context_key": "DE", "context_type": "state"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nid-sec-usace-army-mil/summaries-context-summary', {'context_key': 'DE', 'context_type': 'state'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nid-sec-usace-army-mil/summaries-context-summary", {
  "context_key": "DE",
  "context_type": "state"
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
	result, err := c.Run(ctx, "nid-sec-usace-army-mil/summaries-context-summary", sandbase.Params{
		"context_key": "DE",
		"context_type": "state",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nid-sec-usace-army-mil/summaries-context-summary` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `context_key` | string | yes | Context identifier: usa for nation, or two-letter state code (e.g. DE, CA) for state.  |
| `context_type` | string | yes | Geographic summary level: nation or state.  |

## Details

This API returns aggregate dam statistics from the USACE National Inventory of Dams for either the entire United States or an individual state. Responses include total dam counts, average age, hazard classifications, ownership breakdowns, and Emergency Action Plan (EAP) readiness numbers. Requests require specifying the summary level ('nation' or 'state') and the target identifier.

### Use cases

- Evaluate the proportion of high-hazard dams within a specific state for infrastructure risk assessments.
- Compare a state's average dam age and regulatory coverage against nationwide baseline statistics.
- Audit Emergency Action Plan (EAP) compliance rates across dams in a target jurisdiction.
- Quantify the distribution of private, local, and state-owned dams across regional water systems.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nid-sec-usace-army-mil/summaries-context-summary" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"context_key": "DE", "context_type": "state"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `context_key` | string | Yes | Context identifier: usa for nation, or two-letter state code (e.g. DE, CA) for state. |
| `context_type` | string | Yes | Geographic summary level: nation or state. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "average_age_years": 88.93617021276596,
  "context_key": "DE",
  "context_name": "STATE",
  "eap_counts": {
    "no": 4,
    "not_required": 38,
    "yes": 41
  },
  "federal_regulated_pct": "0%",
  "hazard_counts": {
    "high": 57,
    "low": 17,
    "significant": 9,
    "undetermined": 0
  },
  "high_hazard_pct": "60%",
  "hydropower_pct": "0%",
  "owner_counts": {
    "federal": 0,
    "local": 15,
    "private": 17,
    "public": 0,
    "state": 51,
    "tribe": 0,
    "unlisted": 0
  },
  "state_regulated_pct": "54%",
  "total_dams": 83,
  "usace_count": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_dams` | Total count of registered dams located within the requested geographic context. |
| `average_age_years` | Mean age of dams in the selected area, represented as a decimal number of years. |
| `high_hazard_pct` | Share of dams classified as high hazard potential, formatted as a percentage string (e.g., '60%'). |
| `hazard_counts.high` | Number of dams with a high hazard classification. |
| `hazard_counts.significant` | Number of dams with a significant hazard classification. |
| `eap_counts.yes` | Number of dams that have an active Emergency Action Plan. |
| `owner_counts.state` | Count of dams owned and operated by state government entities. |
| `owner_counts.private` | Count of dams under private ownership. |
| `state_regulated_pct` | Percentage of dams subject to state regulation, formatted as a percentage string. |

### Notes

- Set 'context_type' to 'nation' and 'context_key' to 'usa' for national data, or set 'context_type' to 'state' with a two-letter abbreviation (such as 'DE' or 'CA') for state data.
- Percentage metrics like 'high_hazard_pct' and 'state_regulated_pct' are returned as strings ending with a '%' character rather than numeric floats.
- To view the individual dam records that comprise these totals, search with [nid-sec-usace-army-mil/dams-list-dams](dams-list-dams.md) or query a specific structure using [nid-sec-usace-army-mil/dams-get-dam](dams-get-dam.md).
- Data comes from USACE National Inventory of Dams and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nid-sec-usace-army-mil/summaries-context-summary.json`](../../../catalog/models/nid-sec-usace-army-mil/summaries-context-summary.json) · Store page: https://www.sandbase.ai/model/nid-sec-usace-army-mil/summaries-context-summary
