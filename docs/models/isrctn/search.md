# ISRCTN Study Search API: pricing, parameters and code examples

`isrctn/search` · data API · ISRCTN · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/isrctn.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=isrctn%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find ISRCTN studies on a topic, from a sponsor or funder, in a country or with a recruitment status, before calling study for the full record.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=isrctn%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=isrctn%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "isrctn/search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('isrctn/search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("isrctn/search", {});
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
	result, err := c.Run(ctx, "isrctn/search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/isrctn/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `term` | string |  | Free text searched across the whole record, with AND, OR, NOT, quoted phrases and parentheses, e.g. "tranexamic acid" AND trauma. Field constraints from the ISRCTN API also work (condition:asthma). Unbalanced quotes or…  |
| `phase` | array |  | Any of these phases; combined phases match both (PHASE2 matches Phase I/II, Phase II and Phase II/III).  |
| `title` | string |  | Words in the public or scientific title, or the acronym, matched as a phrase, e.g. "RECOVERY".  |
| `funder` | string |  | Funder name, matched as a phrase, e.g. "Wellcome Trust".  |
| `status` | array |  | Keep studies whose overall or recruitment status is any of these, computed as ISRCTN computes them (see overall_status and recruitment_status). The registry does not index computed statuses, so each page is filtered…  |
| `country` | string |  | Recruitment country as the registry names it ("United Kingdom", "United States of America", "Korea, South"); UK, US, USA and common aliases work. "United Kingdom" also matches studies that list only England, Scotland,…  |
| `sponsor` | string |  | Sponsor organisation, matched as a phrase, e.g. "University of Oxford".  |
| `condition` | string |  | Condition or disease, matched as a phrase, e.g. "breast cancer".  |
| `page_size` | number |  | Studies per page.  |
| `page_token` | string |  | next_page_token from the previous page; return the same filters again.  |
| `study_type` | string |  | Primary study design.  |
| `intervention` | string |  | Intervention, drug or device, matched as a phrase, e.g. "tranexamic acid".  |
| `registered_to` | string |  | Registered on or before this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `updated_since` | string |  | Record edited on or after this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `registered_from` | string |  | Registered (ISRCTN assigned) on or after this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

Search the ISRCTN registry (GET /api/query). Combine free text with condition, intervention, sponsor, funder, title, recruitment country, phase, study type, registration or change dates, and a status filter computed the way ISRCTN computes recruitment status. Returns one page of study summaries, newest registration first, each with its ISRCTN, DOI, statuses, phases, conditions, lead sponsor, enrolment, key dates, countries and any ClinicalTrials.gov numbers, plus a page token. An empty result is a valid empty page.

### When to use

Find ISRCTN studies on a topic, from a sponsor or funder, in a country or with a recruitment status, before calling study for the full record. For a known ISRCTN, URL or NCT/EudraCT/IRAS number, call study directly.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/isrctn/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `condition` | string | No | Condition or disease, matched as a phrase, e.g. "breast cancer". |
| `country` | string | No | Recruitment country as the registry names it ("United Kingdom", "United States of America", "Korea, South"); UK, US, USA and common aliases work. "United Kingdom" also matches studies that list only England, Scotland, Wales or Northern Ireland. |
| `funder` | string | No | Funder name, matched as a phrase, e.g. "Wellcome Trust". |
| `intervention` | string | No | Intervention, drug or device, matched as a phrase, e.g. "tranexamic acid". |
| `page_size` | number | No | Studies per page. |
| `page_token` | string | No | next_page_token from the previous page; return the same filters again. |
| `phase` | array<string> | No | Any of these phases; combined phases match both (PHASE2 matches Phase I/II, Phase II and Phase II/III). |
| `registered_from` | string | No | Registered (ISRCTN assigned) on or after this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `registered_to` | string | No | Registered on or before this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `sponsor` | string | No | Sponsor organisation, matched as a phrase, e.g. "University of Oxford". |
| `status` | array<string> | No | Keep studies whose overall or recruitment status is any of these, computed as ISRCTN computes them (see overall_status and recruitment_status). The registry does not index computed statuses, so each page is filtered after fetching: total_count is null and a page can come back short with a next_page_token. |
| `study_type` | string | No | Primary study design. |
| `term` | string | No | Free text searched across the whole record, with AND, OR, NOT, quoted phrases and parentheses, e.g. "tranexamic acid" AND trauma. Field constraints from the ISRCTN API also work (condition:asthma). Unbalanced quotes or parentheses are refused: the registry would silently match nothing. |
| `title` | string | No | Words in the public or scientific title, or the acronym, matched as a phrase, e.g. "RECOVERY". |
| `updated_since` | string | No | Record edited on or after this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://www.isrctn.com/api/query/format/default?q=condition%3A%22asthma%22%20AND%20%28recruitmentCountry%3A%22United%20Kingdom%22%20OR%20recruitmentCountry%3...",
  "license": {
    "attribution": "Study records from the ISRCTN registry (https://www.isrctn.com), contributed by each study's registering researchers under CC BY 4.0; cite a study by its DOI.",
    "name": "CC BY 4.0",
    "url": "https://creativecommons.org/licenses/by/4.0/"
  },
  "next_page_token": "20260827072933741657_1_a679746c",
  "observed_at_ms": 1792531058355,
  "query": "condition:\"asthma\" AND (recruitmentCountry:\"United Kingdom\" OR recruitmentCountry:\"England\" OR recruitmentCountry:\"Scotland\" OR recruitmentCountry:\"Wales\" OR...",
  "studies": [
    {
      "acronym": "WRAPT",
      "brief_title": "Weight reduction in asthma programme with tirzepatide",
      "completion_date": "2028-01-01",
      "conditions": [
        "Asthma with obesity"
      ],
      "countries": [
        "United Kingdom"
      ],
      "doi": "10.1186/ISRCTN91904759",
      "enrollment": {
        "count": 138,
        "type": "ESTIMATED"
      },
      "has_results": false,
      "interventions": [
        {
          "name": "Tirzepatide",
          "type": "Drug"
        }
      ],
      "isrctn": "ISRCTN91904759",
      "last_updated_date": "2026-10-09",
      "lead_sponsor": {
        "class": null,
        "name": "University of East Anglia"
      },
      "nct_ids": [],
      "official_title": "Weight Reduction in Asthma Programme with Tirzepatide (WRAPT): clinical efficacy and mechanisms of action",
      "overall_status": "ONGOING",
      "phases": [
        "PHASE2"
      ],
      "recruitment_end_date": "2027-10-31",
      "recruitment_start_date": "2026-11-09",
      "recruitment_status": "NOT_YET_RECRUITING",
      "registered_date": "2026-09-21",
      "source_url": "https://www.isrctn.com/ISRCTN91904759",
      "study_type": "INTERVENTIONAL",
      "why_stopped": null
    }
  ],
  "total_count": 177
}
```

### Notes

- Data comes from ISRCTN and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/isrctn/search.json`](../../../catalog/models/isrctn/search.json) · Store page: https://www.sandbase.ai/model/isrctn/search
