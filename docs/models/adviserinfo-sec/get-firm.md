# SEC Investment Adviser Public Disclosure Get Firm API: pricing, parameters and code examples

`adviserinfo-sec/get-firm` · data API · SEC Investment Adviser Public Disclosure · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sec-investment-adviser-public-disclosure.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=adviserinfo-sec%2Fget-firm#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a firm CRD (from `search_firms`, an individual's employments, or a pasted summary URL) and need its registration record and documents.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=adviserinfo-sec%2Fget-firm#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=adviserinfo-sec%2Fget-firm#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "adviserinfo-sec/get-firm", "crd": "7691"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('adviserinfo-sec/get-firm', {'crd': '7691'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("adviserinfo-sec/get-firm", {
  "crd": "7691"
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
	result, err := c.Run(ctx, "adviserinfo-sec/get-firm", sandbase.Params{
		"crd": "7691",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/adviserinfo-sec/get-firm` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `crd` | string |  | CRD number (Central Registration Depository id), digits only, e.g. `7691`. Pattern: ^[0-9]{1,10}$.  |
| `url` | string |  | A pasted summary URL, https://adviserinfo.sec.gov/firm/summary/{crd} (alternative to `crd`).  |

## Details

This API retrieves a firm's complete Investment Adviser Public Disclosure (IAPD) record using its CRD number or public summary URL. It returns registration scopes, SEC identification numbers, addresses, state notice filings, brochure links, and direct URLs to Form ADV and Form CRS filings. It does not include full disclosure text, providing disclosure counts and flags instead.

### Use cases

- Verify the current SEC or state registration status and FINRA approval dates for an advisory firm.
- Retrieve direct PDF download URLs for a firm's Form ADV and Form CRS filings.
- List all jurisdictions where an investment adviser has active notice filings or state registrations.
- Audit surprise examination filings conducted on an adviser by independent accounting firms.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/adviserinfo-sec/get-firm" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"crd": "7691"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `crd` | string | No | CRD number (Central Registration Depository id), digits only, e.g. `7691`. Pattern: ^[0-9]{1,10}$. |
| `url` | string | No | A pasted summary URL, https://adviserinfo.sec.gov/firm/summary/{crd} (alternative to `crd`). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "accountant_surprise_exams": [
    {
      "accountant_firm_name": "PRICEWATERHOUSECOOPERS LLP",
      "encrypted_filing_id": "037D1D30000801F501AF5DB200AD515D056C8CC0",
      "file_status": "FILE",
      "filing_date": "06/24/2026"
    }
  ],
  "adv_filing_date": "12/22/2026",
  "bd_mailing_address": {
    "city": "CHARLOTTE",
    "country": "UNITED STATES",
    "postal_code": "28255",
    "state": "NC",
    "street1": "150 N COLLEGE ST",
    "street2": "NC1-028-29-04"
  },
  "bd_office_address": {
    "city": "NEW YORK",
    "country": "UNITED STATES",
    "postal_code": "10036",
    "state": "NY",
    "street1": "ONE BRYANT PARK",
    "street2": null
  },
  "bd_scope": "ACTIVE",
  "bd_sec_number": "8-7221",
  "brochures": {
    "items": [
      {
        "date_submitted": "10/30/2026",
        "last_confirmed": null,
        "name": "MERRILL LYNCH INVESTMENT ADVISORY PROGRAM BROCHURE",
        "url": "https://files.adviserinfo.sec.gov/IAPD/Content/Common/crd_iapd_Brochure.aspx?BRCHR_VRSN_ID=1062763",
        "version_id": 1062763
      }
    ],
    "part2_exempt": false
  },
  "business_phone": "800-637-7455",
  "compilation_data": [
    {
      "edition_id": 53770,
      "generated_on": "12/27/2026",
      "type": "IA_FIRM_SEC"
    }
  ],
  "crd": "7691",
  "crs": {
    "file_id": "6d029ce0-b6a3-400a-ae1c-0e28efa6b64b",
    "type": "DU"
  },
  "district_name": "New York",
  "documents": {
    "adv_by_section_url": "https://files.adviserinfo.sec.gov/IAPD/crd_iapd_AdvVersionSelector.aspx?ORG_PK=7691",
    "form_adv_pdf_url": "https://reports.adviserinfo.sec.gov/reports/ADV/7691/PDF/7691.pdf",
    "form_crs_pdf_url": "https://reports.adviserinfo.sec.gov/crs/crs_7691.pdf"
  },
  "exempt_reporting_advisers": [],
  "finra_last_approval_date": "01/26/1937",
  "finra_registered": true,
  "firm_size": "Large",
  "firm_status": "Approved",
  "firm_status_date": "03/12/1959",
  "firm_type": "Corporation",
  "fiscal_month_end": "December",
  "formed_date": "11/10/1958",
  "formed_state": "Delaware",
  "ia_name": "MERRILL LYNCH, PIERCE, FENNER & SMITH INCORPORATED",
  "ia_office_address": {
    "city": "NEW YORK",
    "country": "United States",
    "postal_code": "10036",
    "state": "NY",
    "street1": "ONE BRYANT PARK",
    "street2": null
  },
  "ia_scope": "ACTIVE",
  "ia_sec_number": "801-14235",
  "is_ia_firm": null,
  "legacy_report_status": "Not Requested",
  "name": "MERRILL LYNCH, PIERCE, FENNER & SMITH INCORPORATED",
  "non_registered_affiliate_disclosure_count": 197,
  "notice_filings": [
    {
      "effective_date": "12/18/2000",
      "jurisdiction": "Alabama",
      "status": "Notice Filed"
    }
  ],
  "observed_at_ms": 1798442777339,
  "other_names": [
    "MERRILL LYNCH PIERCE FENNER & SMITH"
  ],
  "registration_status": [
    {
      "effective_date": "12/8/1978",
      "jurisdiction": "SEC",
      "status": "Approved"
    }
  ],
  "regulator": "SEC",
  "scope_flags": {
    "era_registered": false,
    "sec_era_registered": false,
    "sec_registered": true,
    "state_era_registered": false,
    "state_registered": false
  },
  "source_url": "https://api.adviserinfo.sec.gov/search/firm/7691?hl=true&nrows=12&query=smith&r=25&sort=score+desc&wt=json",
  "url": "https://adviserinfo.sec.gov/firm/summary/7691"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `crd` | The Central Registration Depository (CRD) identifier assigned to the firm, formatted as a string of digits. |
| `ia_sec_number` | The firm's SEC registration identifier for investment adviser activities, such as '801-14235'. |
| `firm_status` | The current registration status of the firm, such as 'Approved'. |
| `documents.form_adv_pdf_url` | Direct URL to download the firm's complete Form ADV filing in PDF format. |
| `brochures.items[].url` | URL pointing to a specific Form ADV Part 2 narrative brochure submitted by the firm. |
| `registration_status[].jurisdiction` | The regulatory body or state jurisdiction associated with the registration status row, such as 'SEC'. |
| `notice_filings[].jurisdiction` | The state name where the firm maintains a notice filing. |
| `accountant_surprise_exams[].accountant_firm_name` | The name of the accounting firm that conducted the reported surprise examination. |
| `scope_flags.sec_registered` | Boolean indicating whether the firm is actively registered with the SEC as an investment adviser. |

### Notes

- Supply either a numeric `crd` (e.g., '7691') or a full adviser summary `url`;CRD IDs can be found using [adviserinfo-sec/search-firms](search-firms.md).
- Detailed disciplinary and regulatory disclosure narratives are omitted from this endpoint; consult `documents.form_adv_pdf_url` for the full text.
- Individual employee affiliations are not returned here; use [adviserinfo-sec/get-individual](get-individual.md) to look up associated representatives.
- Data comes from SEC Investment Adviser Public Disclosure and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/adviserinfo-sec/get-firm.json`](../../../catalog/models/adviserinfo-sec/get-firm.json) · Store page: https://www.sandbase.ai/model/adviserinfo-sec/get-firm
