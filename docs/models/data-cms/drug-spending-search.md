# CMS data.cms.gov Drug Spending Search API: pricing, parameters and code examples

`data-cms/drug-spending-search` · data API · CMS data.cms.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cms-data-cms-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cms%2Fdrug-spending-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Questions about one drug or a few: "how much did Medicare spend on Eliquis in 2024", "how has Ozempic's cost per dose changed", "what does Medicaid salary for semaglutide", "what does Part B spend on Keytruda (J9271)".

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fdrug-spending-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fdrug-spending-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cms/drug-spending-search", "drug": "eliquis"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cms/drug-spending-search', {'drug': 'eliquis'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cms/drug-spending-search", {
  "drug": "eliquis"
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
	result, err := c.Run(ctx, "data-cms/drug-spending-search", sandbase.Params{
		"drug": "eliquis",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-cms/drug-spending-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `drug` | string | yes | Brand or generic name, or part of one (`Eliquis`, `apixaban`, `semaglutide`), or a Part B HCPCS code (`J9271`). Letters, digits, spaces and - / . , ( ) ' + % # &.  |
| `limit` | number |  | Drugs returned per program, largest latest-year spending first.  |
| `program` | string |  | Search one program; omit to search all three. `part_d`: Medicare Part D, prescriptions patients take themselves. `part_b`: Medicare Part B, drugs given in doctors' offices and hospital outpatient departments, by HCPCS…  |

## Details

This API searches CMS annual drug spending datasets across Medicare Part D, Medicare Part B, and Medicaid to return historical expenditure and utilization metrics for matching medications. It requires a partial or complete brand name, generic name, or Part B HCPCS code, with optional parameters to limit results or filter by program. Responses include up to five years of program spending, claim volume, dosage unit counts, beneficiary counts, and unit cost growth rates.

### Use cases

- Track Medicare Part D total spending, claims, and beneficiary counts for specific brand-name prescription drugs over time.
- Compare Medicaid gross spending and average cost per dosage unit for generic medications across multiple years.
- Analyze annual unit cost changes and compound annual growth rates (CAGR) for clinic-administered Part B therapies via HCPCS codes.
- Identify reported drug manufacturers and review year-over-year pricing trends before manufacturer rebates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cms/drug-spending-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"drug": "eliquis"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `drug` | string | Yes | Brand or generic name, or part of one (`Eliquis`, `apixaban`, `semaglutide`), or a Part B HCPCS code (`J9271`). Letters, digits, spaces and - / . , ( ) ' + % # &. |
| `limit` | number | No | Drugs returned per program, largest latest-year spending first. |
| `program` | string | No | Search one program; omit to search all three. `part_d`: Medicare Part D, prescriptions patients take themselves. `part_b`: Medicare Part B, drugs given in doctors' offices and hospital outpatient departments, by HCPCS code. `medicaid`: Medicaid outpatient prescriptions. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "datasets": [
    {
      "matches": 1,
      "name": "Medicare Part D Spending by Drug",
      "program": "part_d",
      "source_updated_at": "2026-06-09",
      "source_url": "https://data.cms.gov/summary-statistics-on-use-and-payments/medicare-medicaid-spending-by-drug/medicare-part-d-spending-by-drug",
      "years": [
        2020
      ]
    }
  ],
  "drug": "eliquis",
  "license": {
    "attribution": "Source: Centers for Medicare & Medicaid Services (CMS), Medicare Part D Spending by Drug, Medicare Part B Spending by Drug and Medicaid Spending by Drug. Use...",
    "name": "Public domain (U.S. Government work)",
    "url": "https://data.cms.gov/about"
  },
  "results": [
    {
      "average_sales_price": null,
      "avg_spending_per_unit_cagr": {
        "from_year": 2020,
        "percent": 5.1,
        "to_year": 2024
      },
      "avg_spending_per_unit_change": {
        "from_year": 2023,
        "percent": -1.1,
        "to_year": 2024
      },
      "brand_name": "Eliquis",
      "generic_name": "Apixaban",
      "hcpcs_code": null,
      "hcpcs_description": null,
      "manufacturers": [
        "BMS Primarycare"
      ],
      "name_note": null,
      "program": "part_d",
      "source_url": "https://data.cms.gov/summary-statistics-on-use-and-payments/medicare-medicaid-spending-by-drug/medicare-part-d-spending-by-drug",
      "years": [
        {
          "avg_spending_per_beneficiary": 4695.1157126,
          "avg_spending_per_claim": 863.41559248,
          "avg_spending_per_dosage_unit": 9.6370356894,
          "outlier": false,
          "total_beneficiaries": 4424796,
          "total_claims": 24061332,
          "total_dosage_units": 2156238528.8,
          "total_spending": 20774929225,
          "year": 2024
        }
      ]
    }
  ],
  "source_updated_at": "2026-06-09",
  "source_url": "https://data.cms.gov/summary-statistics-on-use-and-payments/medicare-medicaid-spending-by-drug"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `datasets[].matches` | The number of matching drug records found in that specific program's dataset. |
| `results[].brand_name` | The commercial brand name of the drug as recorded in CMS datasets. |
| `results[].generic_name` | The chemical or generic name of the active ingredient. |
| `results[].program` | The CMS program reporting the data: part_d for outpatient prescription benefits, part_b for provider-administered drugs, or medicaid. |
| `results[].avg_spending_per_unit_cagr.percent` | The compound annual growth rate percentage for average spending per dosage unit across the evaluated multi-year period. |
| `results[].years[].year` | The four-digit calendar year for the reported annual summary metrics. |
| `results[].years[].total_spending` | Total gross drug spending in US dollars before manufacturer rebates. |
| `results[].years[].total_dosage_units` | Total count of dosage units (such as tablets, capsules, or milliliters) reimbursed during the calendar year. |
| `results[].years[].total_beneficiaries` | Total number of unique Medicare beneficiaries receiving the drug; this field is null for Medicaid records. |
| `results[].years[].outlier` | Boolean flag indicating whether CMS designated the record as an expenditure or utilization outlier for that year. |

### Notes

- Search queries against the drug parameter match brand names, generic names, and HCPCS codes case-insensitively.
- Reported spending figures are gross expenditures that do not deduct manufacturer rebates or price concessions.
- Queries with no matching drug records return an empty results array with dataset match counts set to 0.
- To analyze overall highest-expenditure drugs rather than searching specific names, query [data-cms/drug-spending-top](drug-spending-top.md), or use [data-cms/drug-spending-records-list](drug-spending-records-list.md) for complete dataset downloads.
- Data comes from CMS data.cms.gov and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cms/drug-spending-search.json`](../../../catalog/models/data-cms/drug-spending-search.json) · Store page: https://www.sandbase.ai/model/data-cms/drug-spending-search
