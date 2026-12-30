# CMS data.cms.gov Drug Spending Top API: pricing, parameters and code examples

`data-cms/drug-spending-top` · data API · CMS data.cms.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cms-data-cms-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cms%2Fdrug-spending-top#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Questions about the top spenders or movers: "which drugs cost Medicare Part D the most in 2024", "which Part B drugs rose fastest in price per unit", "which drugs with over $1 billion in Part D spending cost the most…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fdrug-spending-top#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fdrug-spending-top#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cms/drug-spending-top", "program": "part_d"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cms/drug-spending-top', {'program': 'part_d'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cms/drug-spending-top", {
  "program": "part_d"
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
	result, err := c.Run(ctx, "data-cms/drug-spending-top", sandbase.Params{
		"program": "part_d",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-cms/drug-spending-top` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Calendar year to rank; defaults to the latest year in the current release (2024). Years outside the release are invalid_input.  |
| `limit` | number |  | Limit.  |
| `order` | string |  | `desc` for highest first.  |
| `program` | string | yes | The dataset to rank. `part_d`: Medicare Part D, prescriptions patients take themselves. `part_b`: Medicare Part B, drugs given in doctors' offices and hospital outpatient departments, by HCPCS code. `medicaid`:…  |
| `sort_by` | string |  | `total_beneficiaries` and `avg_spending_per_beneficiary` are Medicare only (Medicaid posts no patient counts). `avg_spending_per_unit_change` ranks the latest year against the year before, so it takes no other `year`;…  |
| `min_total_spending` | number |  | Only drugs with at least this total spending in USD in `year`.  |

## Details

This endpoint returns ranked drug spending and utilization records from CMS datasets for Medicare Part D, Medicare Part B, or Medicaid. It requires the target program and accepts parameters for sort metric, sort direction, spending floor, target year, and result limit.

### Use cases

- Identify the highest-expenditure prescription drugs covered under Medicare Part D for a specific calendar year.
- Find provider-administered Part B drugs experiencing the fastest annual price increases per dosage unit.
- Rank high-spend Medicare medications by average cost per patient.
- Determine the drugs with the highest total claim volumes across Medicaid outpatient programs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cms/drug-spending-top" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"program": "part_d"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `min_total_spending` | number | No | Only drugs with at least this total spending in USD in `year`. |
| `order` | string | No | `desc` for highest first. |
| `program` | string | Yes | The dataset to rank. `part_d`: Medicare Part D, prescriptions patients take themselves. `part_b`: Medicare Part B, drugs given in doctors' offices and hospital outpatient departments, by HCPCS code. `medicaid`: Medicaid outpatient prescriptions. |
| `sort_by` | string | No | `total_beneficiaries` and `avg_spending_per_beneficiary` are Medicare only (Medicaid posts no patient counts). `avg_spending_per_unit_change` ranks the latest year against the year before, so it takes no other `year`; pair it with `min_total_spending` to skip small drugs. |
| `year` | number | No | Calendar year to rank; defaults to the latest year in the current release (2024). Years outside the release are invalid_input. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "datasets": [
    {
      "name": "Medicare Part D Spending by Drug",
      "program": "part_d",
      "source_updated_at": "2026-06-09",
      "source_url": "https://data.cms.gov/summary-statistics-on-use-and-payments/medicare-medicaid-spending-by-drug/medicare-part-d-spending-by-drug",
      "years": [
        2020
      ]
    }
  ],
  "license": {
    "attribution": "Source: Centers for Medicare & Medicaid Services (CMS), Medicare Part D Spending by Drug. Use does not imply CMS endorsement.",
    "name": "Public domain (U.S. Government work)",
    "url": "https://data.cms.gov/about"
  },
  "min_total_spending": null,
  "order": "desc",
  "program": "part_d",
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
  "sort_by": "total_spending",
  "source_updated_at": "2026-06-09",
  "source_url": "https://data.cms.gov/summary-statistics-on-use-and-payments/medicare-medicaid-spending-by-drug/medicare-part-d-spending-by-drug",
  "year": 2024
}
```

### Response fields

| Field | Meaning |
|---|---|
| `program` | The CMS drug program dataset that was ranked, such as part_d, part_b, or medicaid. |
| `year` | The calendar year used as the baseline for ranking. |
| `results[].brand_name` | Trade or brand name of the drug, or null if unbranded. |
| `results[].generic_name` | Chemical or active ingredient name of the drug. |
| `results[].manufacturers[]` | Labeler or manufacturer names associated with the drug record. |
| `results[].avg_spending_per_unit_change.percent` | Percentage change in average spending per dosage unit between the prior year and the target year. |
| `results[].years[].total_spending` | Gross program spending in USD for that calendar year, calculated before manufacturer rebates. |
| `results[].years[].total_beneficiaries` | Number of unique Medicare beneficiaries receiving the drug, or null for Medicaid records. |
| `results[].years[].avg_spending_per_beneficiary` | Average program spending in USD per receiving beneficiary for that calendar year. |
| `results[].years[].avg_spending_per_dosage_unit` | Average program spending in USD for a single dosage unit (such as a tablet or milliliter). |

### Notes

- Sorting by total_beneficiaries or avg_spending_per_beneficiary is restricted to Medicare datasets because Medicaid does not publish patient counts.
- When sorting by avg_spending_per_unit_change, do not provide a custom year; the calculation always evaluates the most recent dataset year against the preceding year.
- Part D and Medicaid datasets are consolidated at the drug level, meaning a drug appears once in rankings regardless of how many manufacturers produce it.
- To retrieve historical records for a specific named medication rather than generating rankings, use [data-cms/drug-spending-search](drug-spending-search.md).
- Data comes from CMS data.cms.gov and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cms/drug-spending-top.json`](../../../catalog/models/data-cms/drug-spending-top.json) · Store page: https://www.sandbase.ai/model/data-cms/drug-spending-top
