# HUD FHA Approved Condominiums search Get Condo Project API: pricing, parameters and code examples

`entp-hud/get-condo-project` · data API · HUD FHA Approved Condominiums search · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hud-fha-approved-condominiums-search.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=entp-hud%2Fget-condo-project#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a condo_id (and optionally a submission) from search_condos or a pasted f17condo-maint.cfm URL and need the project's record.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=entp-hud%2Fget-condo-project#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=entp-hud%2Fget-condo-project#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "entp-hud/get-condo-project", "condo_id": "A014977"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('entp-hud/get-condo-project', {'condo_id': 'A014977'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("entp-hud/get-condo-project", {
  "condo_id": "A014977"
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
	result, err := c.Run(ctx, "entp-hud/get-condo-project", sandbase.Params{
		"condo_id": "A014977",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/entp-hud/get-condo-project` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `condo_id` | string | yes | 7-character FHA condo project id (a letter and six digits, e.g. A014977), or a pasted f17condo-maint.cfm / condoshare.cfm URL carrying key= or condo_id= (its phase/condo_phase is used when `submission` is omitted).  |
| `submission` | string |  | Submission (phase) number, 1 to 3 digits; zero-padded to 3 (default 001). Pattern: ^[0-9]{1,3}$.  |

## Details

This API retrieves detailed property and approval records for a specific HUD FHA-approved condominium project. It requires a 7-character FHA condo project ID or a direct HUD maintenance URL, along with an optional submission phase number. Returned data includes the legal project name, jurisdictional Homeownership Center, physical address, and official approval status dates.

### Use cases

- Verifying if a specific condominium development currently qualifies for FHA loan financing during mortgage origination.
- Retrieving standardized property address data, parcel identifiers, and county codes for title verification.
- Checking the latest approval or expiration dates for a known condominium project phase.
- Looking up full development details using project IDs discovered via [entp-hud/search-condos](search-condos.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/entp-hud/get-condo-project" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"condo_id": "A014977"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `condo_id` | string | Yes | 7-character FHA condo project id (a letter and six digits, e.g. A014977), or a pasted f17condo-maint.cfm / condoshare.cfm URL carrying key= or condo_id= (its phase/condo_phase is used when `submission` is omitted). |
| `submission` | string | No | Submission (phase) number, 1 to 3 digits; zero-padded to 3 (default 001). Pattern: ^[0-9]{1,3}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "block": null,
  "city": "MIAMI",
  "condo_id": "A014977",
  "county_code": "086",
  "county_name": "MIAMI-DADE",
  "jurisdictional_hoc": "Atlanta",
  "last_updated": "03/31/2025",
  "last_updated_iso": "2025-03-31",
  "legal_name": "500 BRICKELL WEST",
  "lot": null,
  "observed_at_ms": 1798473187535,
  "plat": null,
  "source_url": "https://entp.hud.gov/idapp/html/f17condo-maint.cfm?key=A014977&phase=001&mode=Q&came_from=oth",
  "state_name": "Florida",
  "status_date": "03/31/2025",
  "status_date_iso": "2025-03-31",
  "status_label": "Project was approved on",
  "street": "55 SE 6TH ST",
  "submission": "001",
  "zip": "33131"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `condo_id` | The 7-character FHA condominium project identifier, consisting of one letter followed by six digits. |
| `submission` | The three-digit zero-padded submission or phase number for the project. |
| `legal_name` | The registered legal name of the condominium association or project. |
| `jurisdictional_hoc` | The HUD regional Homeownership Center overseeing the condominium's jurisdiction. |
| `status_label` | The status description displayed by HUD, such as indicating project approval or expiration. |
| `status_date_iso` | The date associated with the current project status in ISO 8601 (YYYY-MM-DD) format. |
| `last_updated_iso` | The date the project record was last modified in HUD's system in ISO 8601 (YYYY-MM-DD) format. |
| `street` | Street address of the condominium complex. |
| `county_code` | Three-digit FIPS county code where the project is located. |

### Notes

- The `condo_id` parameter accepts either a 7-character ID (like A014977) or a pasted HUD URL containing `key=` or `condo_id=` parameters.
- The `submission` parameter accepts 1 to 3 digits and automatically zero-pads to 3 digits (defaulting to 001).
- Fields marked as 'N/A' or 'Not Entered' on the source portal are converted to `null`.
- Unknown or missing project IDs trigger a `not_found` error even though HUD's web interface outputs an HTTP 200 page.
- Data comes from HUD FHA Approved Condominiums search and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/entp-hud/get-condo-project.json`](../../../catalog/models/entp-hud/get-condo-project.json) · Store page: https://www.sandbase.ai/model/entp-hud/get-condo-project
