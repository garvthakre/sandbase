# EU Clinical Trials Study API: pricing, parameters and code examples

`euclinicaltrials-eu/study` · data API · EU Clinical Trials · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/eu-clinical-trials.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=euclinicaltrials-eu%2Fstudy#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have an EU CT number (from search or a pasted euclinicaltrials.eu link) or a trial's NCT, EudraCT, ISRCTN or WHO UTN number and need where it runs in Europe, its status per country, eligibility, products, safety…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=euclinicaltrials-eu%2Fstudy#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=euclinicaltrials-eu%2Fstudy#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "euclinicaltrials-eu/study", "eu_ct_number": "2022-500744-38-00"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('euclinicaltrials-eu/study', {'eu_ct_number': '2022-500744-38-00'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("euclinicaltrials-eu/study", {
  "eu_ct_number": "2022-500744-38-00"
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
	result, err := c.Run(ctx, "euclinicaltrials-eu/study", sandbase.Params{
		"eu_ct_number": "2022-500744-38-00",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/euclinicaltrials-eu/study` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A euclinicaltrials.eu trial link: the portal's ?EUCT= link, /ctis-public/view/{EU CT number}, or the API record URL.  |
| `eu_ct_number` | string |  | EU CT number, e.g. 2022-500744-38-00. Pass exactly one of eu_ct_number, url or secondary_id.  |
| `secondary_id` | string |  | An NCT, EudraCT, ISRCTN or WHO UTN number the trial lists; matched exactly against the record. Fails with ambiguous_secondary_id when several trials list it.  |

## Details

This API retrieves a complete Clinical Trials Information System (CTIS) study record by its EU CT number, CTIS portal URL, or secondary trial identifier. It returns protocol details, condition and endpoint definitions, products and active substances, trial events, sponsor details, and country-level authorization and site breakdowns across the EEA.

### Use cases

- Track authorization decisions, trial sites, and recruitment status across specific EU/EEA member states.
- Extract product information, including active substances, ATC codes, and administration routes for tested medicines.
- Audit study eligibility rules, primary endpoints, and inclusion criteria using an external registry identifier like an NCT or EudraCT number.
- Monitor submitted summary results, substantial protocol modifications, and official trial start or end dates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/euclinicaltrials-eu/study" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"eu_ct_number": "2022-500744-38-00"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `eu_ct_number` | string | No | EU CT number, e.g. 2022-500744-38-00. Pass exactly one of eu_ct_number, url or secondary_id. |
| `secondary_id` | string | No | An NCT, EudraCT, ISRCTN or WHO UTN number the trial lists; matched exactly against the record. Fails with ambiguous_secondary_id when several trials list it. |
| `url` | string | No | A euclinicaltrials.eu trial link: the portal's ?EUCT= link, /ctis-public/view/{EU CT number}, or the API record URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://euclinicaltrials.eu/ctis-public-api/retrieve/2022-500744-38-00",
  "applications": [
    {
      "decision_date": "2022-07-04",
      "status": "AUTHORISED",
      "submitted_date": "2022-05-08",
      "type": "INITIAL"
    }
  ],
  "brief_title": "Type of Access to the Blood Circulation During Cardiac Arrest Outside the Hospital",
  "conditions": [
    {
      "name": "Out-of-hospital cardiac arrest (OHCA)",
      "rare_disease": false
    }
  ],
  "decision_date": "2022-07-04",
  "eligibility": {
    "age_groups": [
      "18-64"
    ],
    "exclusion_criteria": [
      "Blunt trauma, penetrating trauma, or burn injuries as suspected cause of the cardiac arrest"
    ],
    "inclusion_criteria": [
      "Out-of-hospital cardiac arrest"
    ],
    "population_groups": [
      "Patients"
    ],
    "sexes": [
      "FEMALE"
    ]
  },
  "end_date": "2025-05-05",
  "estimated_end_date": "2024-03-01",
  "estimated_global_end_date": null,
  "estimated_recruitment_start_date": "2022-05-18",
  "eu_ct_number": "2022-500744-38-00",
  "eudract_number": "2021-005922-82",
  "events": [
    {
      "date": "2022-03-01",
      "detail": null,
      "member_states": [
        "DK"
      ],
      "type": "START_OF_TRIAL"
    }
  ],
  "funders": [
    "TrygFonden"
  ],
  "global_end_date": null,
  "has_results": true,
  "license": {
    "attribution": "Source: EU Clinical Trials Information System (CTIS), European Medicines Agency, https://euclinicaltrials.eu. EMA permits reproduction, including commercial,...",
    "name": "EMA legal notice (reuse with acknowledgement)",
    "url": "https://www.ema.europa.eu/en/about-us/about-website/legal-notice"
  },
  "low_intervention": false,
  "main_objective": "To determine whether there is a difference in return of spontaneous circulation depending on the type of vascular access (intravenous or intraosseous) placed...",
  "member_states": [
    {
      "code": "DK",
      "decision": "AUTHORISED_WITH_CONDITIONS",
      "decision_date": "2022-07-04",
      "name": "Denmark",
      "planned_enrollment": 1470,
      "recruitment_start_date": "2022-03-02",
      "sites": [
        {
          "city": "Næstved",
          "organisation": "Præhospitalt Center, Region Sjælland"
        }
      ],
      "start_date": "2022-03-01",
      "status": "ENDED"
    }
  ],
  "nct_ids": [
    "NCT05205031"
  ],
  "observed_at_ms": 1798478793422,
  "official_title": "Intravenous vs. Intraosseous Vascular Access During Out-of-Hospital Cardiac Arrest – A Randomized Clinical Trial",
  "outside_eea_countries": [],
  "overall_status": "ENDED",
  "paediatric_investigation_plans": [],
  "phase": "Therapeutic exploratory (Phase II)",
  "phases": [
    "PHASE2"
  ],
  "planned_enrollment": {
    "eea": 1470,
    "outside_eea": 0,
    "total": 1470
  },
  "primary_endpoints": [
    "Sustained return of spontaneous circulation (ROSC). ROSC is defined as palpable pulses or other signs of circulation without a need for chest compressions. S..."
  ],
  "products": [
    {
      "active_substances": [
        "ADRENALINE TARTRATE PH. EUR."
      ],
      "atc_code": "C01CA24",
      "eu_product_number": "SCP16873011",
      "marketing_authorisation_number": null,
      "name": "EPINEPHRINE",
      "orphan_designation_number": null,
      "pharmaceutical_form": null,
      "role": "TEST",
      "routes": [
        "INTRAVENOUS BOLUS USE"
      ]
    }
  ],
  "protocol_code": "2.2",
  "results": [
    {
      "final": true,
      "procedure_outcome": null,
      "procedure_outcome_date": null,
      "procedure_type": null,
      "submitted_date": "2026-04-28",
      "type": "SUMMARY"
    }
  ],
  "secondary_endpoints": [
    "Key secondary outcomes will include survival as well as neurological outcome at 30 days. Neurological outcome will be assessed with the modified Rankin Scale..."
  ],
  "secondary_ids": [],
  "source_updated_at": "2026-04-29",
  "source_url": "https://euclinicaltrials.eu/ctis-public/view/2022-500744-38-00?lang=en",
  "sponsors": [
    {
      "commercial": false,
      "name": "Præhospitalet",
      "primary": true,
      "type": "Hospital/Clinic/Other health care facility"
    }
  ],
  "start_date": "2022-03-01",
  "therapeutic_areas": [
    "Diseases [C] - Cardiovascular Diseases [C14]"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `eu_ct_number` | The unique Clinical Trials Information System identifier for the trial. |
| `conditions[]` | List of medical conditions studied and whether each condition is designated as a rare disease. |
| `eligibility` | Patient eligibility criteria, including categorized inclusion and exclusion text, permitted sexes, and age groups. |
| `member_states[]` | Authorizations, enrollment numbers, site locations, and trial status broken down by individual EU/EEA member states. |
| `events[]` | Chronological trial lifecycle events, such as recruitment start and end dates, mapped to ISO country codes. |
| `products[]` | Investigational or reference medicinal products, detailing brand names, active substances, ATC codes, and roles. |
| `primary_endpoints[]` | Primary outcome measures used to evaluate the main objectives of the trial. |
| `applications[]` | Historical application records, including initial submissions and substantial modifications with their authorization dates. |
| `results[]` | Metadata on submitted trial results, including submission dates and summary document types. |

### Notes

- You must supply exactly one of `eu_ct_number`, `url`, or `secondary_id` per request.
- When querying by `secondary_id` (NCT, EudraCT, ISRCTN, or WHO UTN), the call fails with an `ambiguous_secondary_id` error if multiple trials share that identifier.
- If you need to discover EU CT numbers matching specific criteria first, use [euclinicaltrials-eu/search](search.md).
- Data comes from EU Clinical Trials and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/euclinicaltrials-eu/study.json`](../../../catalog/models/euclinicaltrials-eu/study.json) · Store page: https://www.sandbase.ai/model/euclinicaltrials-eu/study
