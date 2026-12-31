# EU Clinical Trials Study Search API: pricing, parameters and code examples

`euclinicaltrials-eu/search` · data API · EU Clinical Trials · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/eu-clinical-trials.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=euclinicaltrials-eu%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find EU trials on a condition or medicine, from a sponsor, in an EU/EEA country, with a status or decided in a period, before calling study for the full record.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=euclinicaltrials-eu%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=euclinicaltrials-eu%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "euclinicaltrials-eu/search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('euclinicaltrials-eu/search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("euclinicaltrials-eu/search", {});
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
	result, err := c.Run(ctx, "euclinicaltrials-eu/search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/euclinicaltrials-eu/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Order by authorisation decision date. CTIS serves the first 10,000 trials of either order.  |
| `phase` | array |  | Any of these phases; integrated phases match both (PHASE2 matches Phase I/II, Phase II and Phase II/III).  |
| `query` | string |  | Words that must all appear in the trial record, matched as whole words without case, e.g. "cardiac arrest", a drug code, or an NCT, EudraCT or WHO UTN number.  |
| `status` | array |  | Overall trial status is any of these. Recruiting trials are AUTHORISED_RECRUITING (authorised, recruitment not started) and ONGOING_RECRUITING.  |
| `product` | string |  | Medicinal product or active substance, brand name or INN, e.g. semaglutide or Keytruda. ATC codes are not matched.  |
| `sponsor` | string |  | Sponsor organisation, e.g. Novo Nordisk.  |
| `condition` | string |  | Medical condition, matched within the condition field without case, e.g. melanoma.  |
| `page_size` | number |  | Trials per page.  |
| `decided_to` | string |  | Authorisation decision on or before this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `page_token` | string |  | next_page_token from the previous page; return the same inputs again.  |
| `started_to` | string |  | Trial started in the EU/EEA on or before this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `has_results` | boolean |  | true keeps trials with results submitted to CTIS, false keeps the rest.  |
| `decided_from` | string |  | Authorisation decision on or after this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `rare_disease` | boolean |  | true keeps trials on a rare disease, false keeps the rest.  |
| `started_from` | string |  | Trial started in the EU/EEA on or after this date, YYYY-MM-DD; trials without a start date are excluded. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `member_states` | array |  | Trials in any of these EU/EEA countries (ISO 3166-1 alpha-2).  |
| `orphan_designation` | boolean |  | true keeps trials of a product with an EU orphan designation.  |

## Details

This API searches the Clinical Trials Information System (CTIS) registry and returns paginated summaries of clinical trials evaluated in the EU and EEA. It filters records by keywords, medical condition, active substance or product name, sponsor, participating member states, trial phase, trial status, and date ranges. Each matched record includes core identifiers, authorization status, participating countries, conditions, products, and key timeline dates.

### Use cases

- Monitor recently authorized clinical trials for a specific medical condition or therapeutic area across the EU.
- Track clinical trial pipelines and active investigational products sponsored by a specific pharmaceutical company.
- Identify active or recruiting clinical studies running within specific EU/EEA member states.
- Discover EU CT trial numbers to look up complete protocol records and site details using the study endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/euclinicaltrials-eu/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `condition` | string | No | Medical condition, matched within the condition field without case, e.g. melanoma. |
| `decided_from` | string | No | Authorisation decision on or after this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `decided_to` | string | No | Authorisation decision on or before this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `has_results` | boolean | No | true keeps trials with results submitted to CTIS, false keeps the rest. |
| `member_states` | array<string> | No | Trials in any of these EU/EEA countries (ISO 3166-1 alpha-2). |
| `orphan_designation` | boolean | No | true keeps trials of a product with an EU orphan designation. |
| `page_size` | number | No | Trials per page. |
| `page_token` | string | No | next_page_token from the previous page; return the same inputs again. |
| `phase` | array<string> | No | Any of these phases; integrated phases match both (PHASE2 matches Phase I/II, Phase II and Phase II/III). |
| `product` | string | No | Medicinal product or active substance, brand name or INN, e.g. semaglutide or Keytruda. ATC codes are not matched. |
| `query` | string | No | Words that must all appear in the trial record, matched as whole words without case, e.g. "cardiac arrest", a drug code, or an NCT, EudraCT or WHO UTN number. |
| `rare_disease` | boolean | No | true keeps trials on a rare disease, false keeps the rest. |
| `sort` | string | No | Order by authorisation decision date. CTIS serves the first 10,000 trials of either order. |
| `sponsor` | string | No | Sponsor organisation, e.g. Novo Nordisk. |
| `started_from` | string | No | Trial started in the EU/EEA on or after this date, YYYY-MM-DD; trials without a start date are excluded. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `started_to` | string | No | Trial started in the EU/EEA on or before this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `status` | array<string> | No | Overall trial status is any of these. Recruiting trials are AUTHORISED_RECRUITING (authorised, recruitment not started) and ONGOING_RECRUITING. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://euclinicaltrials.eu/ctis-public-api/search",
  "license": {
    "attribution": "Source: EU Clinical Trials Information System (CTIS), European Medicines Agency, https://euclinicaltrials.eu. EMA permits reproduction, including commercial,...",
    "name": "EMA legal notice (reuse with acknowledgement)",
    "url": "https://www.ema.europa.eu/en/about-us/about-website/legal-notice"
  },
  "next_page_token": "10_10000_1747e5ed",
  "observed_at_ms": 1798476249679,
  "search_criteria": {},
  "sort": "newest_decision",
  "studies": [
    {
      "conditions": "Solid Tumors",
      "decision_date": "2026-12-24",
      "end_date": null,
      "eu_ct_number": "2026-528634-37-00",
      "global_end_date": null,
      "has_results": false,
      "last_updated_date": "2026-12-24",
      "member_states": [
        {
          "code": "FR",
          "decision_date": "2026-12-24",
          "name": "France",
          "status": "AUTHORISED_RECRUITMENT_PENDING"
        }
      ],
      "official_title": "RMC-6236-200: A Rollover Study of Continued Daraxonrasib Monotherapy in Patients from Parent Study Amgen 20230223 Subprotocol C in France",
      "outside_eea": false,
      "overall_status": "AUTHORISED_RECRUITMENT_PENDING",
      "phase": "Phase I and Phase II (Integrated) - Other",
      "phases": [
        "PHASE1"
      ],
      "planned_enrollment_eea": 4,
      "products": "DARAXONRASIB (RMC-6236)",
      "protocol_code": "RMC-6236-200",
      "source_url": "https://euclinicaltrials.eu/ctis-public/view/2026-528634-37-00?lang=en",
      "sponsor": "Revolution Medicines Inc.",
      "start_date": null,
      "therapeutic_areas": [
        "Diseases [C] - Neoplasms [C04]"
      ]
    }
  ],
  "total_count": 13112
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of clinical trial records matching the provided search filters. |
| `next_page_token` | Opaque cursor string passed to the page_token parameter to retrieve the next page of results. |
| `studies[].eu_ct_number` | Unique European Union Clinical Trial identifier assigned to the trial in CTIS (format YYYY-NNNNNN-NN-NN). |
| `studies[].official_title` | Full registered scientific or official title of the clinical trial. |
| `studies[].overall_status` | Current overall regulatory status of the trial across CTIS, such as AUTHORISED_RECRUITMENT_PENDING. |
| `studies[].sponsor` | Name of the sponsor organization responsible for initiating and managing the trial. |
| `studies[].conditions` | Medical conditions or target indications addressed by the study as text. |
| `studies[].products` | Investigational medicinal products or active substances evaluated in the study. |
| `studies[].member_states[].code` | ISO 3166-1 alpha-2 country code of an EU/EEA member state participating in the trial. |
| `studies[].decision_date` | Date of the authorization decision formatted as YYYY-MM-DD. |

### Notes

- Date parameters (decided_from, decided_to, started_from, started_to) require the YYYY-MM-DD format.
- CTIS returns results sorted by authorization decision date and caps pagination depth at the first 10,000 trials.
- Pagination is cursor-based: pass next_page_token into page_token alongside the original request filters to fetch subsequent pages.
- To retrieve full trial dossiers using an identifier from studies[].eu_ct_number, call [euclinicaltrials-eu/study](study.md).
- Data comes from EU Clinical Trials and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/euclinicaltrials-eu/search.json`](../../../catalog/models/euclinicaltrials-eu/search.json) · Store page: https://www.sandbase.ai/model/euclinicaltrials-eu/search
