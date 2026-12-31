# Texas Comptroller Franchise Account Details API: pricing, parameters and code examples

`comptroller-texas/get-franchise-account` · data API · Texas Comptroller · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/texas-comptroller.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=comptroller-texas%2Fget-franchise-account#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

The taxpayer_id comes from search_franchise_entities (or from a pasted account-status URL).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=comptroller-texas%2Fget-franchise-account#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=comptroller-texas%2Fget-franchise-account#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "comptroller-texas/get-franchise-account", "taxpayer_id": "32090340699"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('comptroller-texas/get-franchise-account', {'taxpayer_id': '32090340699'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("comptroller-texas/get-franchise-account", {
  "taxpayer_id": "32090340699"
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
	result, err := c.Run(ctx, "comptroller-texas/get-franchise-account", sandbase.Params{
		"taxpayer_id": "32090340699",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/comptroller-texas/get-franchise-account` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted account status URL: https://comptroller.texas.gov/taxes/franchise/account-status/search/{taxpayer_id}.  |
| `taxpayer_id` | string |  | Texas 11-digit taxpayer number, with or without the 1-8-2 dashes. Pattern: ^[0-9]{11}$\|^[0-9]-[0-9]{8}-[0-9]{2}$.  |

## Details

This API retrieves the Texas franchise tax account status and registration details for a taxable entity. It accepts an 11-digit Texas taxpayer ID or an official account status search URL. Returned data includes legal business standing, Secretary of State filing info, registered agent, and public information report officers.

### Use cases

- Confirm whether an entity currently holds active rights to transact business in Texas.
- Identify current corporate officers, directors, and managers filed in the latest Public Information Report.
- Retrieve the official registered agent name and office address for serving legal notices.
- Verify Texas Secretary of State registration dates and official file numbers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/comptroller-texas/get-franchise-account" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"taxpayer_id": "32090340699"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `taxpayer_id` | string | No | Texas 11-digit taxpayer number, with or without the 1-8-2 dashes. Pattern: ^[0-9]{11}$/^[0-9]-[0-9]{8}-[0-9]{2}$. |
| `url` | string | No | A pasted account status URL: https://comptroller.texas.gov/taxes/franchise/account-status/search/{taxpayer_id}. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "dba_name": null,
  "ein": null,
  "last_updated": "2026-12-28T06:45:25.000Z",
  "layout_code": 13,
  "mailing_address": {
    "city": "AUSTIN",
    "state": "TX",
    "street": "3571 FAR WEST BLVD PMB 3900",
    "zip": "78731",
    "zip4": "3064"
  },
  "name": "TESLA MOTORS CLUB LLC",
  "observed_at_ms": 1798442602530,
  "officer_count": 2,
  "officers": [
    {
      "active_year": "2026",
      "city": "LAS VEGAS",
      "name": "DANIEL SACKS",
      "source": "SOS",
      "state": "NV",
      "street": "9280 ENCOUNTER AVE",
      "title": "DIRECTOR",
      "zip": "89143"
    }
  ],
  "registered_agent": {
    "city": "AUSTIN",
    "name": "REGISTERED AGENTS INC.",
    "state": "TX",
    "street": "5900 BALCONES DRIVE, SUITE 100",
    "zip": "78731"
  },
  "report_year": "2026",
  "right_to_transact_tx": "ACTIVE",
  "right_to_transact_tx_link": null,
  "sos_file_number": "0805105776",
  "sos_registration_effective_date": "2023-06-09",
  "sos_registration_status": "ACTIVE",
  "source_url": "https://comptroller.texas.gov/taxes/franchise/account-status/search/32090340699",
  "state_of_formation": "TX",
  "taxpayer_id": "32090340699"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The legal registered name of the taxable entity. |
| `taxpayer_id` | The 11-digit Texas taxpayer identification number without dashes. |
| `right_to_transact_tx` | The entity's current standing to do business in Texas, such as ACTIVE. |
| `sos_file_number` | The 10-digit file number assigned by the Texas Secretary of State. |
| `sos_registration_status` | The business entity status recorded with the Secretary of State. |
| `mailing_address.street` | The street or PO box address on file for the entity's mailing communications. |
| `registered_agent.name` | The legal name of the entity's appointed registered agent. |
| `officers[].name` | The full name of an officer, director, manager, or partner. |
| `officers[].title` | The corporate or organizational role held by the individual, such as DIRECTOR or MANAGING P. |
| `officers[].source` | The filing source for the officer entry, such as SOS or CPA. |

### Notes

- You can look up the required taxpayer number by entity name using [comptroller-texas/search-franchise-entities](search-franchise-entities.md).
- Taxpayer IDs can be provided as a continuous 11-digit string or formatted with standard 1-8-2 dashes.
- Entities registered only for sales tax and not set up for franchise tax return a not_found error status.
- Data comes from Texas Comptroller and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/comptroller-texas/get-franchise-account.json`](../../../catalog/models/comptroller-texas/get-franchise-account.json) · Store page: https://www.sandbase.ai/model/comptroller-texas/get-franchise-account
