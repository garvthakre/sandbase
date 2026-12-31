# CMS Medicare Drug Prices ASP Pricing Payment Limits API: pricing, parameters and code examples

`cms/asp-pricing-payment-limits` · data API · CMS Medicare Drug Prices · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cms-medicare-drug-prices.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cms%2Fasp-pricing-payment-limits#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For "what does Medicare Part B salary for Keytruda this quarter", "what is the ASP payment limit for J9271", "which HCPCS code bills NDC 00006-3026-02 and how many billing units does it hold" or "what does Medicare salary…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cms%2Fasp-pricing-payment-limits#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cms%2Fasp-pricing-payment-limits#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cms/asp-pricing-payment-limits"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cms/asp-pricing-payment-limits', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cms/asp-pricing-payment-limits", {});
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
	result, err := c.Run(ctx, "cms/asp-pricing-payment-limits", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cms/asp-pricing-payment-limits` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ndc` | string |  | An NDC-11 as 11 digits (`00006302602`) or hyphenated 5-4-2 (`00006-3026-02`), a hyphenated 10-digit NDC (4-4-2, 5-3-2 or 5-4-1), or an NDC-9 product code (`00006-3026`). A bare 10-digit NDC is ambiguous and rejected.…  |
| `drug` | string |  | Brand or generic name, matched case-insensitively anywhere in the code's short description (`Inj pembrolizumab`) or in a crosswalk drug name (`Keytruda`): `keytruda`, `pembrolizumab`, `trastuzumab`. Biosimilars are…  |
| `hcpcs` | string |  | A HCPCS Level II code, a letter and four digits: `J9271`. CPT codes (five digits) are AMA copyright and not served.  |
| `limit` | number |  | Most codes to return.  |
| `offset` | number |  | Codes to skip; pass `next_offset` for the next page.  |
| `quarter` | string |  | Quarter the payment limits apply to, `2026-Q4`; defaults to the newest CMS has posted. `quarters_available` lists every quarter CMS links (from 2021-Q1). Pattern: ^[0-9]{4}-[Qq][1-4]$.  |
| `include_ndcs` | boolean |  | List each code's NDCs from the crosswalk. Defaults to true when `drug`, `hcpcs` or `ndc` is given, false otherwise; `ndc_count` is always given. With `ndc`, only the matching NDCs are listed.  |

## Details

This API returns Medicare Part B quarterly drug payment allowance limits by HCPCS Level II code, joined with the CMS ASP NDC-HCPCS crosswalk. It accepts queries filtered by drug name, HCPCS code, NDC, or target calendar quarter, or pages through all codes when no filters are provided. Each record provides the payment limit per billing unit, beneficiary coinsurance, dosage specifications, and associated NDC package details.

### Use cases

- Look up the current Medicare Part B payment limit and billing unit for a specific HCPCS code like J9271.
- Identify which HCPCS billing code maps to a specific NDC and see how many billable units it contains.
- Determine the beneficiary coinsurance percentage and allowance amount for physician-administered brand-name drugs.
- Retrieve all active National Drug Codes (NDCs) associated with a given Part B billing code for a specific quarter.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cms/asp-pricing-payment-limits" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `drug` | string | No | Brand or generic name, matched case-insensitively anywhere in the code's short description (`Inj pembrolizumab`) or in a crosswalk drug name (`Keytruda`): `keytruda`, `pembrolizumab`, `trastuzumab`. Biosimilars are listed under their brand names (`zarxio`), so the generic name finds only the reference product. |
| `hcpcs` | string | No | A HCPCS Level II code, a letter and four digits: `J9271`. CPT codes (five digits) are AMA copyright and not served. |
| `include_ndcs` | boolean | No | List each code's NDCs from the crosswalk. Defaults to true when `drug`, `hcpcs` or `ndc` is given, false otherwise; `ndc_count` is always given. With `ndc`, only the matching NDCs are listed. |
| `limit` | number | No | Most codes to return. |
| `ndc` | string | No | An NDC-11 as 11 digits (`00006302602`) or hyphenated 5-4-2 (`00006-3026-02`), a hyphenated 10-digit NDC (4-4-2, 5-3-2 or 5-4-1), or an NDC-9 product code (`00006-3026`). A bare 10-digit NDC is ambiguous and rejected. Matches the crosswalk's NDCs. |
| `offset` | number | No | Codes to skip; pass `next_offset` for the next page. |
| `quarter` | string | No | Quarter the payment limits apply to, `2026-Q4`; defaults to the newest CMS has posted. `quarters_available` lists every quarter CMS links (from 2021-Q1). Pattern: ^[0-9]{4}-[Qq][1-4]$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asp_data_quarter": "2026-Q3",
  "crosswalk_file_name": "section 508 version of January 2027 Medicare Part B NDC-HCPCS Crosswalk 122226.csv",
  "crosswalk_file_url": "https://www.cms.gov/files/zip/january-2027-ndc-hcpcs-crosswalk-12-22-2026-final-file.zip",
  "effective_from": "2027-01-01",
  "effective_to": "2027-03-31",
  "license": {
    "attribution": "Source: Centers for Medicare & Medicaid Services (CMS), Medicare Part B Drug Average Sales Price (ASP) payment allowance limits and ASP NDC-HCPCS crosswalk. ...",
    "name": "Public domain (U.S. Government work)",
    "url": "https://www.cms.gov/about-cms/web-policies-important-links/about-website/link-to-us"
  },
  "next_offset": 10,
  "offset": 0,
  "payment_file_name": "section 508 version of January 2027 Medicare Part B Payment Limit File 121826.csv",
  "payment_file_url": "https://www.cms.gov/files/zip/january-2027-medicare-part-b-payment-limit-files-12-22-2026-final-file.zip",
  "quarter": "2027-Q1",
  "quarters_available": [
    "2027-Q1"
  ],
  "results": [
    {
      "blood_awp_percentage": null,
      "blood_limit": null,
      "clotting_factor": false,
      "coinsurance_percentage": 20,
      "dosage": "1 ML",
      "hcpcs_code": "A9573",
      "ndc_count": 15,
      "ndcs": null,
      "notes": null,
      "payment_limit": 3.139,
      "short_description": "Inj, gadopiclenol, 1 ml",
      "vaccine_awp_percentage": null,
      "vaccine_limit": null
    }
  ],
  "source_url": "https://www.cms.gov/medicare/payment/part-b-drugs/asp-pricing-files",
  "total_count": 897
}
```

### Response fields

| Field | Meaning |
|---|---|
| `quarter` | The calendar quarter for which the payment limits are active, formatted as YYYY-QX. |
| `effective_from` | The starting date for the payment limit validity period in YYYY-MM-DD format. |
| `effective_to` | The ending date for the payment limit validity period in YYYY-MM-DD format. |
| `total_count` | Total number of HCPCS codes matching the query criteria across all pages. |
| `results[].hcpcs_code` | The five-character HCPCS Level II code (a letter followed by four digits). |
| `results[].short_description` | CMS short text description of the drug and administration method. |
| `results[].dosage` | The official billing unit and dosage amount associated with one unit of the HCPCS code. |
| `results[].payment_limit` | Medicare Part B payment allowance limit in USD per billing unit. |
| `results[].coinsurance_percentage` | The percentage of the payment limit that is the beneficiary's coinsurance responsibility. |
| `results[].ndc_count` | The number of National Drug Codes crosswalked to this HCPCS code in the target quarter. |

### Notes

- Queries accept HCPCS Level II codes, hyphenated or 11-digit NDCs, and drug names; CPT codes (numeric five digits) are excluded due to AMA copyright.
- Paginate through matching records using `limit` and `offset`, and use `next_offset` from the response to request subsequent pages.
- The `include_ndcs` parameter defaults to false on global listings, but automatically defaults to true when querying by `drug`, `hcpcs`, or `ndc`.
- To track pricing trends for a single HCPCS code across multiple historical quarters, use [cms/asp-pricing-payment-limit-history](asp-pricing-payment-limit-history.md), or use [cms/negotiated-prices-search](negotiated-prices-search.md) for IRA negotiated drug prices.
- Data comes from CMS Medicare Drug Prices and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cms/asp-pricing-payment-limits.json`](../../../catalog/models/cms/asp-pricing-payment-limits.json) · Store page: https://www.sandbase.ai/model/cms/asp-pricing-payment-limits
