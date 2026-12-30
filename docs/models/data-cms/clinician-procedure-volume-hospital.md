# CMS data.cms.gov Clinician Procedure Volume Hospital API: pricing, parameters and code examples

`data-cms/clinician-procedure-volume-hospital` · data API · CMS data.cms.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cms-data-cms-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cms%2Fclinician-procedure-volume-hospital#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up a hospital's CMS star rating and how many of its measures are better, no different or worse than national rates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fclinician-procedure-volume-hospital#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fclinician-procedure-volume-hospital#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cms/clinician-procedure-volume-hospital", "ccn": "240010"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cms/clinician-procedure-volume-hospital', {'ccn': '240010'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cms/clinician-procedure-volume-hospital", {
  "ccn": "240010"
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
	result, err := c.Run(ctx, "data-cms/clinician-procedure-volume-hospital", sandbase.Params{
		"ccn": "240010",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-cms/clinician-procedure-volume-hospital` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ccn` | string | yes | Six-character CMS Certification Number (CCN), as returned by the matching search function. Pattern: ^[0-9A-Za-z]{6}$.  |

## Details

This API returns details for a single hospital from CMS Care Compare, including facility metadata, emergency capabilities, and Birthing-Friendly status. It requires a six-character CMS Certification Number (CCN) and provides the facility's Overall Hospital Quality Star Rating alongside performance measure group breakdowns.

### Use cases

- Look up a hospital's official CMS Overall Hospital Quality Star Rating using its CCN.
- Check whether a specific hospital offers emergency services or has earned a Birthing-Friendly designation.
- Evaluate hospital performance across clinical measure groups including mortality, safety of care, and readmissions.
- Compare how many reported measures for a facility perform better, worse, or no different than national benchmarks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cms/clinician-procedure-volume-hospital" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ccn": "240010"}'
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
  "address": "1216 SECOND STREET SOUTHWEST",
  "birthing_friendly": true,
  "ccn": "240010",
  "city": "ROCHESTER",
  "county": "OLMSTED",
  "emergency_services": true,
  "hospital_type": "Acute Care Hospitals",
  "measure_groups": {
    "mortality": {
      "better": 6,
      "facility_measures": 8,
      "footnote": null,
      "measures_in_group": 8,
      "no_different": 2,
      "worse": 0
    },
    "patient_experience": {
      "facility_measures": 15,
      "footnote": null,
      "measures_in_group": 15
    },
    "readmission": {
      "better": 4,
      "facility_measures": 11,
      "footnote": null,
      "measures_in_group": 11,
      "no_different": 7,
      "worse": 0
    },
    "safety_of_care": {
      "better": 6,
      "facility_measures": 8,
      "footnote": null,
      "measures_in_group": 8,
      "no_different": 2,
      "worse": 0
    },
    "timely_and_effective_care": {
      "facility_measures": 9,
      "footnote": null,
      "measures_in_group": 10
    }
  },
  "name": "MAYO CLINIC HOSPITAL ROCHESTER",
  "overall_rating": 5,
  "overall_rating_footnote": null,
  "ownership": "Voluntary non-profit - Church",
  "phone": "(507) 255-5123",
  "source_url": "https://data.cms.gov/provider-data/api/1/datastore/query/xubh-q36u/0?conditions%5B0%5D%5Bproperty%5D=facility_id&conditions%5B0%5D%5Bvalue%5D=240010&limit=2",
  "state": "MN",
  "zip_code": "55902"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `ccn` | The six-character CMS Certification Number identifying the hospital. |
| `name` | The registered legal or operational name of the hospital facility. |
| `hospital_type` | The category of the facility, such as Acute Care Hospitals. |
| `emergency_services` | A boolean indicating whether the facility provides emergency services. |
| `birthing_friendly` | A boolean flag indicating if the facility holds the CMS Birthing-Friendly quality designation. |
| `overall_rating` | The CMS Overall Hospital Quality Star Rating, represented as an integer from 1 to 5. |
| `measure_groups.mortality.better` | The number of evaluated mortality measures where the facility performed better than the national rate. |
| `measure_groups.readmission.no_different` | The count of readmission measures where hospital outcomes showed no statistically significant difference from national rates. |
| `measure_groups.safety_of_care.facility_measures` | The total number of safety-of-care measures reported by this specific facility. |

### Notes

- The required `ccn` parameter must be a six-character alphanumeric string matching the pattern `^[0-9A-Za-z]{6}$`.
- If you do not have a facility's CCN, search or list facilities first using [data-cms/clinician-procedure-volume-hospitals](clinician-procedure-volume-hospitals.md).
- Rating footnotes and measure counts may return null or omit sub-counts (like `better` or `worse`) depending on measure category definitions and data availability.
- Data comes from CMS data.cms.gov and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cms/clinician-procedure-volume-hospital.json`](../../../catalog/models/data-cms/clinician-procedure-volume-hospital.json) · Store page: https://www.sandbase.ai/model/data-cms/clinician-procedure-volume-hospital
