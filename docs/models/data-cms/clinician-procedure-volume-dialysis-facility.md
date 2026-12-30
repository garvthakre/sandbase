# CMS data.cms.gov Clinician Procedure Volume Dialysis Facility API: pricing, parameters and code examples

`data-cms/clinician-procedure-volume-dialysis-facility` · data API · CMS data.cms.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cms-data-cms-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cms%2Fclinician-procedure-volume-dialysis-facility#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up a dialysis facility's CMS star rating and patient outcomes versus expected.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fclinician-procedure-volume-dialysis-facility#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fclinician-procedure-volume-dialysis-facility#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cms/clinician-procedure-volume-dialysis-facility", "ccn": "242309"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cms/clinician-procedure-volume-dialysis-facility', {'ccn': '242309'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cms/clinician-procedure-volume-dialysis-facility", {
  "ccn": "242309"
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
	result, err := c.Run(ctx, "data-cms/clinician-procedure-volume-dialysis-facility", sandbase.Params{
		"ccn": "242309",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-cms/clinician-procedure-volume-dialysis-facility` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ccn` | string | yes | Six-character CMS Certification Number (CCN), as returned by the matching search function. Pattern: ^[0-9A-Za-z]{6}$.  |

## Details

This API retrieves detailed operational data, CMS star ratings, and clinical quality measures for a single dialysis facility. It requires a six-character CMS Certification Number (CCN) to look up the facility.

### Use cases

- Assess dialysis facility performance benchmarks and star ratings during health plan credentialing.
- Display available treatment modalities, such as home hemodialysis training, on healthcare provider directories.
- Compare standardized patient outcomes like infection, hospitalization, and mortality rates against expected benchmarks.
- Monitor first-year kidney transplant waitlist rates across chain-affiliated dialysis centers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cms/clinician-procedure-volume-dialysis-facility" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ccn": "242309"}'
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
  "address": "201 W CENTER ST, EI-1G",
  "address_line_2": null,
  "ccn": "242309",
  "certification_date": "1977-09-01",
  "chain_organization": "Mayo Clinic Dialysis",
  "chain_owned": true,
  "city": "ROCHESTER",
  "county": "Olmsted",
  "late_shift": false,
  "name": "MAYO DIALYSIS ROCHESTER METHODIST HOSP",
  "network": 11,
  "offers_home_hemodialysis_training": true,
  "offers_in_center_hemodialysis": true,
  "offers_peritoneal_dialysis": true,
  "outcomes": {
    "bloodstream_infection": {
      "availability_code": "001",
      "category": "As Expected",
      "lower_limit": 0.63,
      "patients": null,
      "period": {
        "end": "2025-12-31",
        "start": "2025-01-01"
      },
      "upper_limit": 1.96,
      "value": 1.16
    },
    "emergency_visits": {
      "availability_code": "001",
      "category": "As Expected",
      "lower_limit": 0.95,
      "patients": 79,
      "period": {
        "end": "2025-12-31",
        "start": "2025-01-01"
      },
      "upper_limit": 2.38,
      "value": 1.43
    },
    "emergency_visits_after_discharge": {
      "availability_code": "001",
      "category": "As Expected",
      "lower_limit": 0.74,
      "patients": 140,
      "period": {
        "end": "2025-12-31",
        "start": "2024-01-01"
      },
      "upper_limit": 2.07,
      "value": 1.34
    },
    "first_year_transplant_waitlist": {
      "availability_code": "001",
      "category": "Better than Expected",
      "lower_limit": 1.58,
      "patients": 87,
      "period": {
        "end": "2024-12-31",
        "start": "2022-01-01"
      },
      "upper_limit": 3.9,
      "value": 2.55
    },
    "fistula": {
      "availability_code": "001",
      "category": "As Expected",
      "lower_limit": 25,
      "patients": 87,
      "period": null,
      "upper_limit": 68.1,
      "value": 46.6
    },
    "hospitalization": {
      "availability_code": "001",
      "category": "As Expected",
      "lower_limit": 100.4,
      "patients": 112,
      "period": {
        "end": "2025-12-31",
        "start": "2025-01-01"
      },
      "upper_limit": 223.8,
      "value": 145.3
    },
    "modality_switch": {
      "availability_code": "001",
      "category": "Worse than Expected",
      "lower_limit": 0,
      "patients": 78,
      "period": {
        "end": "2024-12-31",
        "start": "2022-01-01"
      },
      "upper_limit": 0.52,
      "value": 0
    },
    "prevalent_transplant_waitlist": {
      "availability_code": "001",
      "category": "As Expected",
      "lower_limit": 16,
      "patients": 113,
      "period": null,
      "upper_limit": 48.2,
      "value": 29.6
    },
    "readmission": {
      "availability_code": "001",
      "category": "As Expected",
      "lower_limit": 18.5,
      "patients": 103,
      "period": {
        "end": "2025-12-31",
        "start": "2025-01-01"
      },
      "upper_limit": 41.7,
      "value": 28.6
    },
    "survival": {
      "availability_code": "001",
      "category": "As Expected",
      "lower_limit": 11.5,
      "patients": 455,
      "period": {
        "end": "2025-12-31",
        "start": "2022-01-01"
      },
      "upper_limit": 27.9,
      "value": 17.4
    },
    "transfusion": {
      "availability_code": "001",
      "category": "As Expected",
      "lower_limit": 20.3,
      "patients": 63,
      "period": {
        "end": "2025-12-31",
        "start": "2025-01-01"
      },
      "upper_limit": 102.9,
      "value": 41.4
    }
  },
  "ownership": "Non-profit",
  "phone": "(507) 266-8733",
  "source_url": "https://data.cms.gov/provider-data/api/1/datastore/query/23ew-n7w9/0?conditions%5B0%5D%5Bproperty%5D=cms_certification_number_ccn&conditions%5B0%5D%5Bvalue%5...",
  "star_rating": 2,
  "star_rating_availability_code": "001",
  "star_rating_period": {
    "end": "2025-12-31",
    "start": "2022-01-01"
  },
  "state": "MN",
  "stations": 39,
  "zip_code": "55905"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `ccn` | The unique six-character alphanumeric CMS Certification Number for the facility. |
| `chain_organization` | The name of the healthcare chain organization operating the facility, or null if independently operated. |
| `stations` | The total count of operational dialysis stations installed at the facility. |
| `star_rating` | The overall CMS Care Compare star rating for the facility, represented as an integer. |
| `star_rating_period.start` | The start date of the measurement window for the star rating in YYYY-MM-DD format. |
| `outcomes.survival.category` | The comparative performance tier for patient survival relative to national benchmarks (such as 'As Expected'). |
| `outcomes.survival.value` | The calculated standardized mortality measure for the facility over the evaluation period. |
| `outcomes.bloodstream_infection.lower_limit` | The lower confidence limit for the standardized bloodstream infection ratio. |
| `outcomes.first_year_transplant_waitlist.patients` | The number of eligible patients evaluated for first-year kidney transplant waitlisting. |

### Notes

- The `ccn` parameter must be a six-character alphanumeric string matching the regex `^[0-9A-Za-z]{6}$`.
- To look up valid CCNs by location or provider name, query [data-cms/clinician-procedure-volume-dialysis-facilities](clinician-procedure-volume-dialysis-facilities.md).
- Specific outcome metrics, patient counts, or confidence limits may be null if patient volume does not meet minimum reporting thresholds.
- Data comes from CMS data.cms.gov and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cms/clinician-procedure-volume-dialysis-facility.json`](../../../catalog/models/data-cms/clinician-procedure-volume-dialysis-facility.json) · Store page: https://www.sandbase.ai/model/data-cms/clinician-procedure-volume-dialysis-facility
