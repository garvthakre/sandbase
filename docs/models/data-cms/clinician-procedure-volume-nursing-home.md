# CMS data.cms.gov Clinician Procedure Volume Nursing Home API: pricing, parameters and code examples

`data-cms/clinician-procedure-volume-nursing-home` · data API · CMS data.cms.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cms-data-cms-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cms%2Fclinician-procedure-volume-nursing-home#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up a nursing home's CMS ratings, staffing, inspections and penalties.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fclinician-procedure-volume-nursing-home#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fclinician-procedure-volume-nursing-home#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cms/clinician-procedure-volume-nursing-home", "ccn": "245153"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cms/clinician-procedure-volume-nursing-home', {'ccn': '245153'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cms/clinician-procedure-volume-nursing-home", {
  "ccn": "245153"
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
	result, err := c.Run(ctx, "data-cms/clinician-procedure-volume-nursing-home", sandbase.Params{
		"ccn": "245153",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-cms/clinician-procedure-volume-nursing-home` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ccn` | string | yes | Six-character CMS Certification Number (CCN), as returned by the matching search function. Pattern: ^[0-9A-Za-z]{6}$.  |

## Details

This endpoint returns comprehensive CMS Care Compare data for a single nursing home provider based on its six-character CMS Certification Number (CCN). Returned details include facility identity, star ratings, ownership and chain performance, staffing hours and turnover, recent inspection results, and penalties. You can discover valid CCNs using the [data-cms/clinician-procedure-volume-nursing-homes](clinician-procedure-volume-nursing-homes.md) search endpoint.

### Use cases

- Evaluate a nursing home's staffing adequacy and turnover rates using payroll-based journal metrics.
- Check a facility's compliance record, including citations, survey scores, and financial penalties over the past three years.
- Compare an individual facility's overall and quality star ratings against its parent chain's average performance.
- Verify provider operating status, bed capacity, and whether it operates within a hospital or continuing care retirement community.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cms/clinician-procedure-volume-nursing-home" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ccn": "245153"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ccn` | string | Yes | Six-character CMS Certification Number (CCN), as returned by the matching search function. Pattern: ^[0-9A-Za-z]{6}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "abuse_icon": false,
  "address": "4001 19TH AVENUE NORTHWEST",
  "average_residents_per_day": 57.4,
  "ccn": "245153",
  "certified_beds": 62,
  "chain": {
    "average_health_inspection_rating": 2.4,
    "average_overall_rating": 2.8,
    "average_quality_measure_rating": 2.9,
    "average_staffing_rating": 4,
    "facility_count": 23,
    "id": "75",
    "name": "BENEDICTINE HEALTH SYSTEM"
  },
  "changed_ownership_last_12_months": false,
  "city": "ROCHESTER",
  "continuing_care_retirement_community": true,
  "county": "Olmsted",
  "first_approved_date": "1968-03-14",
  "health_inspection_rating": 3,
  "inside_hospital": false,
  "inspections": {
    "infection_control_citations": null,
    "last_cycle_health_deficiencies": 2,
    "last_standard_survey_date": "2026-04-23",
    "last_survey_over_two_years_ago": false,
    "total_weighted_health_survey_score": 41
  },
  "latitude": 44.0642,
  "legal_business_name": "MADONNA TOWERS OF ROCHESTER, INC",
  "long_stay_quality_measure_rating": 2,
  "longitude": -92.493,
  "name": "MADONNA TOWERS OF ROCHESTER",
  "overall_rating": 3,
  "ownership_type": "Non profit - Corporation",
  "penalties": {
    "fines": 1,
    "fines_total_usd": 10196,
    "payment_denials": 0,
    "total_penalties": 1
  },
  "phone": "5072883911",
  "processing_date": "2026-11-01",
  "provider_type": "Medicare and Medicaid",
  "quality_measure_rating": 2,
  "rating_footnotes": {
    "health_inspection": null,
    "long_stay_quality_measures": null,
    "overall": null,
    "quality_measures": null,
    "short_stay_quality_measures": null,
    "staffing": null
  },
  "short_stay_quality_measure_rating": 3,
  "source_url": "https://data.cms.gov/provider-data/api/1/datastore/query/4pq5-n9py/0?conditions%5B0%5D%5Bproperty%5D=cms_certification_number_ccn&conditions%5B0%5D%5Bvalue%5...",
  "special_focus_status": null,
  "staffing": {
    "administrators_departed": 1,
    "case_mix_adjusted_total_nurse_hours_per_resident_day": 4.68169,
    "lpn_hours_per_resident_day": 0.54162,
    "nurse_aide_hours_per_resident_day": 2.3572,
    "physical_therapist_hours_per_resident_day": 0.13504,
    "rn_hours_per_resident_day": 1.03741,
    "rn_turnover_pct": 57.1,
    "total_nurse_hours_per_resident_day": 3.93623,
    "total_nursing_staff_turnover_pct": 54.2,
    "weekend_total_nurse_hours_per_resident_day": 3.41808
  },
  "staffing_rating": 4,
  "state": "MN",
  "urban": true,
  "zip_code": "55901"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `ccn` | The unique six-character CMS Certification Number identifying the nursing home facility. |
| `overall_rating` | The overall CMS star rating for the facility on a scale from 1 to 5. |
| `chain.average_overall_rating` | The average overall CMS star rating across all facilities affiliated with the provider's parent chain. |
| `inspections.total_weighted_health_survey_score` | The total weighted score derived from standard health inspections and complaint surveys, where lower values indicate fewer or less severe deficiencies. |
| `penalties.fines_total_usd` | Total dollar amount in USD of civil money penalties assessed against the facility over the past three years. |
| `staffing.case_mix_adjusted_total_nurse_hours_per_resident_day` | Case-mix adjusted total nursing hours provided per resident per day, accounting for resident acuity levels. |
| `staffing.total_nursing_staff_turnover_pct` | The percentage of nursing staff who stopped working at the facility over a 12-month reporting period. |
| `first_approved_date` | The date the facility was first approved to participate in Medicare or Medicaid, formatted as YYYY-MM-DD. |

### Notes

- The required 'ccn' parameter must be a six-character alphanumeric string matching the pattern ^[0-9A-Za-z]{6}$.
- Penalties and enforcement metrics reflect actions published by CMS for the rolling three-year window preceding the 'processing_date'.
- To search for facilities or retrieve valid identifiers before calling this endpoint, query [data-cms/clinician-procedure-volume-nursing-homes](clinician-procedure-volume-nursing-homes.md).
- Data comes from CMS data.cms.gov and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cms/clinician-procedure-volume-nursing-home.json`](../../../catalog/models/data-cms/clinician-procedure-volume-nursing-home.json) · Store page: https://www.sandbase.ai/model/data-cms/clinician-procedure-volume-nursing-home
