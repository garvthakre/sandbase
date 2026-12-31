# California CSLB License Details API: pricing, parameters and code examples

`cslb-ca/get-license` · data API · California CSLB · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/california-cslb.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cslb-ca%2Fget-license#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a CSLB license number (from search_contractors_by_name, find_contractors_by_location, list_license_personnel or a pasted LicenseDetail.aspx URL) and need the full license status record.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cslb-ca%2Fget-license#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cslb-ca%2Fget-license#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cslb-ca/get-license", "license_number": "1053788"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cslb-ca/get-license', {'license_number': '1053788'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cslb-ca/get-license", {
  "license_number": "1053788"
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
	result, err := c.Run(ctx, "cslb-ca/get-license", sandbase.Params{
		"license_number": "1053788",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cslb-ca/get-license` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `license_number` | string | yes | CSLB license number (1 to 9 digits, e.g. 1053788) or a cslb.ca.gov URL carrying LicNum=.  |

## Details

The CSLB license detail page (LicenseDetail.aspx?LicNum=) for one contractor license number: business name and DBA, address lines, phone, entity type, issue/reissue/expire dates, the status sentence and whether the license is current and active, additional status lines and the complaint-disclosure link when the board shows one, classifications (code and name), every bond block (Contractor's Bond, Disciplinary Bond, Bond of Qualifying Individual: surety, bond number, amount, effective and cancellation dates, history link), the workers' compensation block (carrier, policy, dates, classification codes) and the Miscellaneous Information action lines. Dates are converted to YYYY-MM-DD; the board's 'Data current as of' stamp is kept verbatim. Fails with not_found when the board answers 'License Number does not exist.'

### When to use

You have a CSLB license number (from search_contractors_by_name, find_contractors_by_location, list_license_personnel or a pasted LicenseDetail.aspx URL) and need the full license status record.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cslb-ca/get-license" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"license_number": "1053788"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `license_number` | string | Yes | CSLB license number (1 to 9 digits, e.g. 1053788) or a cslb.ca.gov URL carrying LicNum=. |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action_items": [
    {
      "date": "2022-01-14",
      "text": "LICENSE REISSUED TO ANOTHER ENTITY"
    }
  ],
  "additional_status": [],
  "address_lines": [
    "PO BOX 423"
  ],
  "bonds": [
    {
      "amount": "$25,000",
      "bond_number": "PB10163411795",
      "cancellation_date": null,
      "effective_date": "2026-06-05",
      "history_url": "https://www.cslb.ca.gov/OnlineServices/CheckLicenseII/ContractorBondingHistory.aspx?LicNum=1053788&BondType=CB",
      "surety": "PHILADELPHIA INDEMNITY INSURANCE COMPANY",
      "surety_code": "H22",
      "text": "This license filed a Contractor's Bond with PHILADELPHIA INDEMNITY INSURANCE COMPANY.",
      "type": "Contractor's Bond"
    }
  ],
  "business_name": "TURNER POOLS INC",
  "classifications": [
    {
      "code": "D35",
      "name": "C-61 / D35 - POOL AND SPA MAINTENANCE",
      "url": "https://www.cslb.ca.gov/About_Us/Library/Licensing_Classifications/Licensing_Classifications_Detail.aspx?Class=D35"
    }
  ],
  "complaint_disclosure_url": null,
  "data_current_as_of": "Data current as of 10/4/2026 2:13:40 PM",
  "dba": "TURNER POOL SERVICES",
  "entity_type": "Corporation",
  "expire_date": "2028-01-31",
  "issue_date": "2019-05-20",
  "license_number": "1053788",
  "observed_at_ms": 1791148420567,
  "personnel_url": "https://www.cslb.ca.gov/OnlineServices/CheckLicenseII/PersonnelList.aspx?LicNum=1053788",
  "phone": "(805) 453-1205",
  "reissue_date": "2022-01-14",
  "source_url": "https://www.cslb.ca.gov/OnlineServices/CheckLicenseII/LicenseDetail.aspx?LicNum=1053788",
  "status_is_active": true,
  "status_text": "This license is current and active.",
  "workers_comp": {
    "carrier": "EVEREST NATIONAL INSURANCE COMPANY",
    "carrier_code": "282",
    "class_codes": [
      {
        "code": "9097",
        "description": "Swimming Pool Cleaning/Servicing"
      }
    ],
    "effective_date": "2026-06-15",
    "expire_date": "2027-06-15",
    "history_url": "https://www.cslb.ca.gov/OnlineServices/CheckLicenseII/WCHistory.aspx?LicNum=1053788",
    "policy_number": "7600025649261",
    "text": "This license has workers compensation insurance with the EVEREST NATIONAL INSURANCE COMPANY"
  }
}
```

### Notes

- Data comes from California CSLB and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cslb-ca/get-license.json`](../../../catalog/models/cslb-ca/get-license.json) · Store page: https://www.sandbase.ai/model/cslb-ca/get-license
