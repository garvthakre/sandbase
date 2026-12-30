# CMS data.cms.gov Clinician Procedure Volume Home Health Agency API: pricing, parameters and code examples

`data-cms/clinician-procedure-volume-home-health-agency` · data API · CMS data.cms.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cms-data-cms-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cms%2Fclinician-procedure-volume-home-health-agency#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up a home health agency's CMS star rating, services and quality measures.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fclinician-procedure-volume-home-health-agency#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fclinician-procedure-volume-home-health-agency#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cms/clinician-procedure-volume-home-health-agency", "ccn": "247180"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cms/clinician-procedure-volume-home-health-agency', {'ccn': '247180'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cms/clinician-procedure-volume-home-health-agency", {
  "ccn": "247180"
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
	result, err := c.Run(ctx, "data-cms/clinician-procedure-volume-home-health-agency", sandbase.Params{
		"ccn": "247180",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-cms/clinician-procedure-volume-home-health-agency` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ccn` | string | yes | Six-character CMS Certification Number (CCN), as returned by the matching search function. Pattern: ^[0-9A-Za-z]{6}$.  |

## Details

This API returns profile and quality performance metrics for a single CMS-certified home health agency using its six-character CMS Certification Number (CCN). It provides agency contact and ownership details, services offered, the overall quality of patient care star rating, twelve OASIS clinical quality measures, and claims-based risk-standardized outcomes.

### Use cases

- Verify whether a specific home health agency provides specialized care such as occupational therapy or speech pathology.
- Evaluate an agency's quality of care using its overall star rating and specific OASIS measure values.
- Assess post-care clinical outcomes by reviewing claims-based rates for hospital readmissions and discharge to the community.
- Analyze Medicare cost efficiency by checking an agency's spending-per-episode ratio relative to the national median.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cms/clinician-procedure-volume-home-health-agency" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ccn": "247180"}'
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
  "address": "1800 HIGH POINTE LANE NW, SUITE 250",
  "ccn": "247180",
  "certification_date": "1985-01-25",
  "city": "ROCHESTER",
  "claims_measures": {
    "discharge_to_community": {
      "denominator": 83,
      "footnote": null,
      "lower_limit": 89.52,
      "numerator": 76,
      "observed_rate": 91.57,
      "performance": "Better Than National Rate",
      "risk_standardized_rate": 97.59,
      "upper_limit": 102.89
    },
    "potentially_preventable_hospitalization": {
      "denominator": 17,
      "footnote": "The number of patient episodes for this measure is too small to report.",
      "lower_limit": null,
      "numerator": null,
      "observed_rate": null,
      "performance": null,
      "risk_standardized_rate": null,
      "upper_limit": null
    },
    "potentially_preventable_readmission": {
      "denominator": 74,
      "footnote": null,
      "lower_limit": 3.03,
      "numerator": 4,
      "observed_rate": 5.41,
      "performance": "Same As National Rate",
      "risk_standardized_rate": 4.27,
      "upper_limit": 5.97
    }
  },
  "medicare_spending_per_episode": {
    "episodes": 176,
    "footnote": null,
    "ratio_to_national": 0.9
  },
  "name": "STANLEY JONES AND ASSOCIATES",
  "ownership": "NON-PROFIT",
  "phone": "5072880064",
  "quality_measures": {
    "bathing_improved": {
      "denominator": 44,
      "footnote": null,
      "numerator": 37,
      "value": 89.69
    },
    "bed_transfer_improved": {
      "denominator": 44,
      "footnote": null,
      "numerator": 39,
      "value": 90.39
    },
    "breathing_improved": {
      "denominator": 31,
      "footnote": null,
      "numerator": 28,
      "value": 93.78
    },
    "discharge_function_score": {
      "denominator": 45,
      "footnote": null,
      "numerator": 39,
      "value": 86.67
    },
    "falls_with_major_injury": {
      "denominator": 54,
      "footnote": null,
      "numerator": 0,
      "value": 0
    },
    "health_info_to_patient": {
      "denominator": 41,
      "footnote": null,
      "numerator": 30,
      "value": 73.17
    },
    "health_info_to_provider": {
      "denominator": null,
      "footnote": "The number of patient episodes for this measure is too small to report.",
      "numerator": null,
      "value": null
    },
    "medication_issues_addressed": {
      "denominator": 54,
      "footnote": null,
      "numerator": 51,
      "value": 94.44
    },
    "oral_medications_improved": {
      "denominator": 42,
      "footnote": null,
      "numerator": 31,
      "value": 78.4
    },
    "pressure_ulcers_worsened": {
      "denominator": 46,
      "footnote": null,
      "numerator": 0,
      "value": 0
    },
    "timely_start_of_care": {
      "denominator": 54,
      "footnote": null,
      "numerator": 30,
      "value": 55.56
    },
    "walking_improved": {
      "denominator": 44,
      "footnote": null,
      "numerator": 37,
      "value": 86.03
    }
  },
  "services": {
    "home_health_aide": false,
    "medical_social": false,
    "nursing": true,
    "occupational_therapy": true,
    "physical_therapy": true,
    "speech_pathology": false
  },
  "source_url": "https://data.cms.gov/provider-data/api/1/datastore/query/6jpm-sxkc/0?conditions%5B0%5D%5Bproperty%5D=cms_certification_number_ccn&conditions%5B0%5D%5Bvalue%5...",
  "star_rating": 3,
  "star_rating_footnote": null,
  "state": "MN",
  "zip_code": "55901"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `ccn` | Six-character CMS Certification Number identifying the home health agency. |
| `ownership` | Legal ownership and operating structure of the agency, such as NON-PROFIT. |
| `star_rating` | CMS Quality of Patient Care star rating representing overall clinical performance. |
| `services.nursing` | Boolean indicating whether the agency provides skilled nursing services. |
| `claims_measures.discharge_to_community.risk_standardized_rate` | Risk-standardized percentage of patient episodes resulting in discharge back to the community. |
| `claims_measures.potentially_preventable_readmission.performance` | Categorical performance comparison against national benchmarks, such as 'Same As National Rate'. |
| `quality_measures.walking_improved.value` | Percentage of patients who showed improvement in ambulation or walking. |
| `medicare_spending_per_episode.ratio_to_national` | Ratio comparing the agency's average Medicare spend per episode to the national average. |

### Notes

- The input `ccn` must be a six-character alphanumeric string matching the regex pattern ^[0-9A-Za-z]{6}$.
- To look up agency CCN values by name or location, use [data-cms/clinician-procedure-volume-home-health-agencies](clinician-procedure-volume-home-health-agencies.md).
- Measures that have insufficient patient volume to report return `null` for numerical rates alongside an explanatory string in the `footnote` field.
- Data comes from CMS data.cms.gov and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cms/clinician-procedure-volume-home-health-agency.json`](../../../catalog/models/data-cms/clinician-procedure-volume-home-health-agency.json) · Store page: https://www.sandbase.ai/model/data-cms/clinician-procedure-volume-home-health-agency
