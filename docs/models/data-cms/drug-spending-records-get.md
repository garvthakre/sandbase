# CMS data.cms.gov Drug Spending Records Get API: pricing, parameters and code examples

`data-cms/drug-spending-records-get` · data API · CMS data.cms.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cms-data-cms-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cms%2Fdrug-spending-records-get#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Re-read one record returned by records_list, or look up a known drug/manufacturer/year such as `part_d_annual|Eliquis|Apixaban|Overall|2024`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fdrug-spending-records-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fdrug-spending-records-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cms/drug-spending-records-get", "source_record_id": "part_d_annual|1st Tier Unifine Pentips|Pen Needle, Diabetic|Overall|2024"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cms/drug-spending-records-get', {'source_record_id': 'part_d_annual|1st Tier Unifine Pentips|Pen Needle, Diabetic|Overall|2024'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cms/drug-spending-records-get", {
  "source_record_id": "part_d_annual|1st Tier Unifine Pentips|Pen Needle, Diabetic|Overall|2024"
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
	result, err := c.Run(ctx, "data-cms/drug-spending-records-get", sandbase.Params{
		"source_record_id": "part_d_annual|1st Tier Unifine Pentips|Pen Needle, Diabetic|Overall|2024",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-cms/drug-spending-records-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `source_record_id` | string | yes | `<dataset>\|<key columns>\|<period>`: `part_d_annual\|Brnd_Name\|Gnrc_Name\|Mftr_Name\|YYYY`, `part_b_annual\|HCPCS_Cd\|Brnd_Name\|YYYY`, `medicaid_annual\|Brnd_Name\|Gnrc_Name\|Mftr_Name\|YYYY`,…  |

## Details

Returns a single drug spending record matching a specific compound identifier from CMS public datasets. It requires a pipe-delimited `source_record_id` combining the dataset name, key identifying attributes, and the reporting period.

### Use cases

- Look up annual Medicare Part D spending, claims, and beneficiary counts for a known brand, generic, manufacturer, and year.
- Re-fetch detailed metrics for a specific identifier retrieved via data-cms/drug-spending-records-list.
- Retrieve annual Medicare Part B pricing and spending using an HCPCS code, brand name, and year.
- Inspect geographic prescriber-level spending records for a specific drug and region code.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cms/drug-spending-records-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"source_record_id": "part_d_annual|1st Tier Unifine Pentips|Pen Needle, Diabetic|Overall|2024"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `source_record_id` | string | Yes | `<dataset>/<key columns>/<period>`: `part_d_annual/Brnd_Name/Gnrc_Name/Mftr_Name/YYYY`, `part_b_annual/HCPCS_Cd/Brnd_Name/YYYY`, `medicaid_annual/Brnd_Name/Gnrc_Name/Mftr_Name/YYYY`, `part_d_quarterly/Brnd_Name/Gnrc_Name/Mftr_Name/Year label`, `part_b_quarterly/HCPCS_Cd/Brnd_Name/Year label`, `part_d_geography/Prscrbr_Geo_Lvl/Prscrbr_Geo_Cd/Brnd_Name/Gnrc_Name` (code empty for National). Values exactly as CMS spells them, case-sensitive. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "dataset": "part_d_annual",
  "dataset_uuid": "7e0b4365-fd63-4a29-8f5e-e0ac9f66a81b",
  "license": {
    "attribution": "Source: Centers for Medicare & Medicaid Services (CMS), Medicare Part D Spending by Drug. Use does not imply CMS endorsement.",
    "name": "Public domain (U.S. Government work)",
    "url": "https://data.cms.gov/about"
  },
  "observed_at_ms": 1798478787101,
  "publication_id": "da5ff50b-e5da-42de-b68b-6cfac1f64f35",
  "published_at": "2026-06-25",
  "record": {
    "antibiotic_drug": null,
    "antipsychotic_drug": null,
    "avg_asp_price": null,
    "avg_spending_per_beneficiary": 49.082629108,
    "avg_spending_per_claim": 27.657671958,
    "avg_spending_per_dosage_unit": 0.2059251004,
    "brand_name": "1st Tier Unifine Pentips",
    "cagr_avg_spending_per_dosage_unit": -0.013806371,
    "change_avg_spending_per_dosage_unit_prior_year": -0.093487366,
    "dataset": "part_d_annual",
    "dataset_uuid": "7e0b4365-fd63-4a29-8f5e-e0ac9f66a81b",
    "drug_uses": null,
    "ge65_beneficiary_suppression_flag": null,
    "ge65_suppression_flag": null,
    "ge65_total_30day_fills": null,
    "ge65_total_beneficiaries": null,
    "ge65_total_claims": null,
    "ge65_total_drug_cost": null,
    "generic_name": "Pen Needle, Diabetic",
    "geography_code": null,
    "geography_level": null,
    "geography_name": null,
    "hcpcs_code": null,
    "hcpcs_description": null,
    "lis_beneficiary_cost_share": null,
    "manufacturer_count": 1,
    "manufacturer_name": "Overall",
    "non_lis_beneficiary_cost_share": null,
    "opioid_drug": null,
    "opioid_long_acting_drug": null,
    "outlier_flag": false,
    "period": "2024",
    "period_kind": "year",
    "publication_id": "da5ff50b-e5da-42de-b68b-6cfac1f64f35",
    "retrieved_at": "2026-12-28T17:26:26Z",
    "source_record_id": "part_d_annual|1st Tier Unifine Pentips|Pen Needle, Diabetic|Overall|2024",
    "source_url": "https://data.cms.gov/data-api/v1/dataset/da5ff50b-e5da-42de-b68b-6cfac1f64f35/data?size=50&filter%5BBrnd_Name%5D=1st%20Tier%20Unifine%20Pentips&filter%5BGnrc...",
    "spending_basis": "gross_of_rebates",
    "total_30day_fills": null,
    "total_beneficiaries": 213
  },
  "retrieved_at": "2026-12-28T17:26:26Z",
  "source_url": "https://data.cms.gov/data-api/v1/dataset/da5ff50b-e5da-42de-b68b-6cfac1f64f35/data?size=50&filter%5BBrnd_Name%5D=1st%20Tier%20Unifine%20Pentips&filter%5BGnrc...",
  "version": "2024-01-01"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `dataset` | Identifier of the CMS drug spending dataset containing the record, such as part_d_annual. |
| `publication_id` | UUID representing the specific CMS dataset publication release. |
| `record.source_record_id` | Pipe-delimited compound identifier containing the dataset name, dimension keys, and reporting period. |
| `record.brand_name` | Brand name of the drug exactly as reported by CMS. |
| `record.generic_name` | Generic or chemical description of the drug. |
| `record.total_spending` | Total gross drug spending in USD for the specified period. |
| `record.total_claims` | Total count of Medicare or Medicaid claims filed for the drug during the period. |
| `record.total_beneficiaries` | Total number of unique beneficiaries who received the drug. |
| `record.avg_spending_per_beneficiary` | Average spending in USD per beneficiary. |
| `record.avg_spending_per_dosage_unit` | Average spending in USD per unit of dosage. |

### Notes

- The `source_record_id` parameter is case-sensitive and must match the exact pipe-delimited format for the target dataset, such as `part_d_annual|Brnd_Name|Gnrc_Name|Mftr_Name|YYYY`.
- Malformed IDs return an invalid input error, while formatted keys that do not match any entry return a not found response.
- To search or enumerate records without knowing the exact composite key, query [data-cms/drug-spending-records-list](drug-spending-records-list.md) or [data-cms/drug-spending-search](drug-spending-search.md).
- Data comes from CMS data.cms.gov and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cms/drug-spending-records-get.json`](../../../catalog/models/data-cms/drug-spending-records-get.json) · Store page: https://www.sandbase.ai/model/data-cms/drug-spending-records-get
