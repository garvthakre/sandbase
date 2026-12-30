# CMS data.cms.gov Drug Spending Records List API: pricing, parameters and code examples

`data-cms/drug-spending-records-list` · data API · CMS data.cms.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cms-data-cms-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cms%2Fdrug-spending-records-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Collect every row of a dataset.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fdrug-spending-records-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fdrug-spending-records-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cms/drug-spending-records-list", "dataset": "part_d_annual"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cms/drug-spending-records-list', {'dataset': 'part_d_annual'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cms/drug-spending-records-list", {
  "dataset": "part_d_annual"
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
	result, err := c.Run(ctx, "data-cms/drug-spending-records-list", sandbase.Params{
		"dataset": "part_d_annual",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-cms/drug-spending-records-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dataset` | string | yes | Dataset key: part_d_annual (Medicare Part D Spending by Drug), part_d_quarterly (Medicare Quarterly Part D Spending by Drug), part_b_annual (Medicare Part B Spending by Drug), part_b_quarterly (Medicare Quarterly Part…  |
| `page_size` | number |  | Source rows per page (default 1000, maximum 5000: the API silently caps larger sizes). Annual pages yield five records per row.  |
| `continuation` | string |  | Opaque cursor from the previous page's meta.page.next_cursor (also derivable from next_offset). Pins the release; a moved release fails with publication_changed.  |

## Details

This endpoint returns the complete contents of a specified CMS drug spending dataset in pages of up to 5,000 source rows. It requires a valid `dataset` key and accepts pagination cursors to stream subsequent pages. Spending figures are reported gross of manufacturer rebates, and annual datasets are unpivoted to provide one record per restated year.

### Use cases

- Export full baseline snapshots of Medicare Part D or Part B annual drug spending.
- Ingest multi-year utilization trends, claim counts, and spending metrics for diabetic supplies or specialty pharmaceuticals.
- Monitor prescription metrics and beneficiary reach across all reported generic and brand-name drugs.
- Extract historical drug spending tables downstream to detect release-over-release restatements and deltas.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cms/drug-spending-records-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset": "part_d_annual"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque cursor from the previous page's meta.page.next_cursor (also derivable from next_offset). Pins the release; a moved release fails with publication_changed. |
| `dataset` | string | Yes | Dataset key: part_d_annual (Medicare Part D Spending by Drug), part_d_quarterly (Medicare Quarterly Part D Spending by Drug), part_b_annual (Medicare Part B Spending by Drug), part_b_quarterly (Medicare Quarterly Part B Spending by Drug), medicaid_annual (Medicaid Spending by Drug), part_d_geography (Medicare Part D Prescribers - by Geography and Drug). |
| `page_size` | number | No | Source rows per page (default 1000, maximum 5000: the API silently caps larger sizes). Annual pages yield five records per row. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content_hash": "08c444a0025124026f6e5812b9cb13fe3194796a",
  "count": 5000,
  "dataset": "part_d_annual",
  "dataset_uuid": "7e0b4365-fd63-4a29-8f5e-e0ac9f66a81b",
  "has_more": true,
  "license": {
    "attribution": "Source: Centers for Medicare & Medicaid Services (CMS), Medicare Part D Spending by Drug. Use does not imply CMS endorsement.",
    "name": "Public domain (U.S. Government work)",
    "url": "https://data.cms.gov/about"
  },
  "next_offset": 1000,
  "observed_at_ms": 1798476239342,
  "offset": 0,
  "publication_id": "da5ff50b-e5da-42de-b68b-6cfac1f64f35",
  "published_at": "2026-06-25",
  "records": [
    {
      "antibiotic_drug": null,
      "antipsychotic_drug": null,
      "avg_asp_price": null,
      "avg_spending_per_beneficiary": 74.560025078,
      "avg_spending_per_claim": 26.682351357,
      "avg_spending_per_dosage_unit": 0.217701046,
      "brand_name": "1st Tier Unifine Pentips",
      "cagr_avg_spending_per_dosage_unit": null,
      "change_avg_spending_per_dosage_unit_prior_year": null,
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
      "period": "2020",
      "period_kind": "year",
      "publication_id": "da5ff50b-e5da-42de-b68b-6cfac1f64f35",
      "retrieved_at": "2026-12-28T16:43:58Z",
      "source_record_id": "part_d_annual|1st Tier Unifine Pentips|Pen Needle, Diabetic|Overall|2020",
      "source_url": "https://data.cms.gov/data-api/v1/dataset/da5ff50b-e5da-42de-b68b-6cfac1f64f35/data?size=50&filter%5BBrnd_Name%5D=1st%20Tier%20Unifine%20Pentips&filter%5BGnrc...",
      "spending_basis": "gross_of_rebates",
      "total_30day_fills": null,
      "total_beneficiaries": 1595
    }
  ],
  "retrieved_at": "2026-12-28T16:43:58Z",
  "rows": 1000,
  "source_url": "https://data.cms.gov/data-api/v1/dataset/da5ff50b-e5da-42de-b68b-6cfac1f64f35/data?size=1000&offset=0",
  "total_rows": 14536,
  "version": "2024-01-01"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `dataset` | The key identifier of the requested dataset, such as 'part_d_annual'. |
| `count` | Total number of unpivoted record items returned in the current page. |
| `rows` | Number of source data rows processed to generate the records on this page. |
| `total_rows` | Total count of source rows available across the entire dataset release. |
| `has_more` | Boolean flag indicating whether additional pages of records remain. |
| `records[].brand_name` | Commercial brand name of the prescribed drug or medical supply. |
| `records[].generic_name` | Active ingredient or generic classification of the item. |
| `records[].period` | Reporting year or calendar quarter associated with the metric row. |
| `records[].total_spending` | Aggregate program drug cost in US dollars, gross of manufacturer rebates. |
| `records[].source_record_id` | Unique compound key identifying the specific drug, manufacturer, and period entry. |

### Notes

- For initial requests, provide `dataset` and omit `continuation`; subsequent pages require passing the returned cursor until `has_more` becomes false.
- Pagination cursors pin both the dataset release UUID and CSV checksum; if a new release is published mid-pagination, requests fail with `publication_changed` rather than mixing versions.
- The `page_size` parameter defaults to 1,000 source rows and is capped at 5,000; annual datasets expand to five records per source row.
- To view available datasets and their metadata before querying records, consult [data-cms/drug-spending-drug-spending-datasets](drug-spending-drug-spending-datasets.md).
- Data comes from CMS data.cms.gov and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cms/drug-spending-records-list.json`](../../../catalog/models/data-cms/drug-spending-records-list.json) · Store page: https://www.sandbase.ai/model/data-cms/drug-spending-records-list
