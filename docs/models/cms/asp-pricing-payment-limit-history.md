# CMS Medicare Drug Prices Asp Pricing Payment Limit History API: pricing, parameters and code examples

`cms/asp-pricing-payment-limit-history` · data API · CMS Medicare Drug Prices · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cms-medicare-drug-prices.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cms%2Fasp-pricing-payment-limit-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For "how has Medicare's Part B payment limit for Keytruda (J9271) changed since 2021", "track a biosimilar's payment limit quarter by quarter" or "when did J9299 first get a payment limit".

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cms%2Fasp-pricing-payment-limit-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cms%2Fasp-pricing-payment-limit-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cms/asp-pricing-payment-limit-history", "hcpcs": "J9271"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cms/asp-pricing-payment-limit-history', {'hcpcs': 'J9271'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cms/asp-pricing-payment-limit-history", {
  "hcpcs": "J9271"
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
	result, err := c.Run(ctx, "cms/asp-pricing-payment-limit-history", sandbase.Params{
		"hcpcs": "J9271",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cms/asp-pricing-payment-limit-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `to` | string |  | Last quarter to read; defaults to the newest. Pattern: ^[0-9]{4}-[Qq][1-4]$.  |
| `from` | string |  | First quarter to read, `2024-Q1`; defaults to the oldest CMS links. Pattern: ^[0-9]{4}-[Qq][1-4]$.  |
| `hcpcs` | string | yes | A HCPCS Level II code, a letter and four digits: `J9271`. CPT codes (five digits) are AMA copyright and not served.  |

## Details

This API returns the quarterly Medicare Part B payment allowance limit history for a single HCPCS Level II drug code starting from 2021-Q1. It requires a HCPCS Level II code and accepts optional start and end quarters to constrain the range. Each record includes payment limits per billing unit, effective dates, underlying ASP data quarters, and source file metadata.

### Use cases

- Track historical quarterly payment allowance changes for a specific biologic like pembrolizumab (J9271).
- Determine the exact quarter and file when a newly approved drug or biosimilar first appeared with an established payment limit.
- Compare payment limits across consecutive quarters to monitor pricing trends for Medicare Part B reimbursement.
- Verify the specific CMS ASP data quarter and source file underlying a past Medicare Part B payment calculation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cms/asp-pricing-payment-limit-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"hcpcs": "J9271"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `from` | string | No | First quarter to read, `2024-Q1`; defaults to the oldest CMS links. Pattern: ^[0-9]{4}-[Qq][1-4]$. |
| `hcpcs` | string | Yes | A HCPCS Level II code, a letter and four digits: `J9271`. CPT codes (five digits) are AMA copyright and not served. |
| `to` | string | No | Last quarter to read; defaults to the newest. Pattern: ^[0-9]{4}-[Qq][1-4]$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "dosage": "1 MG",
  "hcpcs_code": "J9271",
  "license": {
    "attribution": "Source: Centers for Medicare & Medicaid Services (CMS), Medicare Part B Drug Average Sales Price (ASP) payment allowance limits and ASP NDC-HCPCS crosswalk. ...",
    "name": "Public domain (U.S. Government work)",
    "url": "https://www.cms.gov/about-cms/web-policies-important-links/about-website/link-to-us"
  },
  "quarters": [
    {
      "asp_data_quarter": "2020-Q3",
      "blood_limit": null,
      "coinsurance_percentage": null,
      "dosage": "1 MG",
      "effective_from": "2021-01-01",
      "effective_to": "2021-03-31",
      "file_name": "section 508 version of January 2021 ASP Pricing File updated 112321.csv",
      "file_url": "https://www.cms.gov/files/zip/january-2021-asp-pricing-file.zip",
      "notes": null,
      "payment_limit": 50.648,
      "quarter": "2021-Q1",
      "vaccine_limit": null
    }
  ],
  "quarters_read": 25,
  "quarters_without_code": [],
  "short_description": "Inj pembrolizumab",
  "source_url": "https://www.cms.gov/medicare/payment/part-b-drugs/asp-pricing-files"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `hcpcs_code` | The HCPCS Level II code requested, consisting of a single letter followed by four digits. |
| `dosage` | The standard billing unit and strength associated with the drug code, such as '1 MG'. |
| `short_description` | The CMS short text description for the HCPCS code. |
| `quarters[].quarter` | The calendar year and quarter format (YYYY-QQ) representing the pricing period. |
| `quarters[].payment_limit` | The Medicare Part B payment allowance limit in USD per billing unit. |
| `quarters[].effective_from` | The start date of the quarter's pricing limit in YYYY-MM-DD format. |
| `quarters[].effective_to` | The end date of the quarter's pricing limit in YYYY-MM-DD format. |
| `quarters[].asp_data_quarter` | The earlier calendar quarter whose manufacturer-reported Average Sales Price data determined the payment limit. |
| `quarters[].file_name` | The specific CSV filename from the CMS ASP pricing release that contained the record. |
| `quarters_without_code` | A list of quarters evaluated in the range where the specified HCPCS code was not present in the CMS file. |

### Notes

- The `hcpcs` parameter accepts HCPCS Level II codes only (one letter and four digits); 5-digit numeric CPT codes are not supported.
- The optional `from` and `to` parameters must match the `YYYY-Q#` pattern (e.g., `2024-Q1`).
- To find a drug's HCPCS Level II code before requesting historical data, query [cms/asp-pricing-payment-limits](asp-pricing-payment-limits.md).
- If a code does not appear in any scanned file within the requested range, the API returns a `not_found` result.
- Data comes from CMS Medicare Drug Prices and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cms/asp-pricing-payment-limit-history.json`](../../../catalog/models/cms/asp-pricing-payment-limit-history.json) · Store page: https://www.sandbase.ai/model/cms/asp-pricing-payment-limit-history
