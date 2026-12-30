# Pracuj.pl Search Offers API: pricing, parameters and code examples

`pracuj-pl/search-offers` · data API · Pracuj.pl · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pracuj-pl.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pracuj-pl%2Fsearch-offers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find offers and their offer_id values; pass the same criteria with the next page number to paginate.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pracuj-pl%2Fsearch-offers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pracuj-pl%2Fsearch-offers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pracuj-pl/search-offers"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pracuj-pl/search-offers', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pracuj-pl/search-offers", {});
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
	result, err := c.Run(ctx, "pracuj-pl/search-offers", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pracuj-pl/search-offers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | City name as Pracuj.pl spells it, e.g. "Warszawa" (use `suggest` with kind=location).  |
| `page` | number |  | 1-based page number.  |
| `sort` | string |  | Sort order: the site's default relevance blend (hybrid), newest first (date), best match (accuracy) or highest salary (salary). Omitted: the site default.  |
| `remote` | boolean |  | true: only offers flagged as remote work (`rw`).  |
| `keyword` | string |  | Job title, skill or employer keywords (the site's `kw` box).  |
| `language` | string |  | Language of the labels and summaries returned by the site.  |
| `page_size` | number |  | Groups per page; the site accepts up to 100.  |
| `radius_km` | number |  | Search radius around `city` in kilometres; the site offers 0, 10, 20, 30, 50 and 100 (default 30 when a city is given).  |
| `region_ids` | array |  | Voivodeship (region) ids (`r`), e.g. 7 for mazowieckie; the ids that `get_offer` reports as `workplaces[].region_id`. Not covered by `facets` or `dictionary` (the site exposes no public region table).  |
| `subservice` | string |  | Pracuj.pl sub-site to search: all offers (www.pracuj.pl), IT (it.pracuj.pl), blue collar, sales or engineering.  |
| `work_modes` | array |  | Work mode codes (`wm`).  |
| `employer_id` | number |  | Restrict to one employer's offers (`eid`; the employer id from search or offer results).  |
| `with_salary` | boolean |  | true: only offers that display a salary (`hs`).  |
| `category_ids` | array |  | Category ids (`cc`), from `dictionary` name=categories or `facets`.  |
| `contract_type_ids` | array |  | Contract type ids (`tc`), keys from `facets` dimension contract_types.  |
| `work_schedule_ids` | array |  | Work schedule ids (`ws`), keys from `facets` dimension work_schedules.  |
| `position_level_ids` | array |  | Position level (seniority) ids (`et`), from `dictionary` name=position_levels.  |
| `include_whole_poland` | boolean |  | With a city: also include offers advertised for the whole of Poland (the site's `iwhpl` switch).  |

## Details

The Pracuj.pl Search Offers API retrieves paginated job listings grouped by posting, including employer details, workplace locations, salary text, and contract metadata. It accepts search keywords, target cities, and various filter IDs such as categories, position levels, and work modes. Use this endpoint to find matching positions and obtain offer identifiers for detailed inspection.

### Use cases

- Discover job postings matching specific technical keywords and city locations.
- Filter active job listings by work mode such as remote work or contract type.
- Track newly published vacancies from a specific employer ID over time.
- Collect offer IDs to fetch comprehensive posting data using the offer lookup endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pracuj-pl/search-offers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_ids` | array<number> | No | Category ids (`cc`), from `dictionary` name=categories or `facets`. |
| `city` | string | No | City name as Pracuj.pl spells it, e.g. "Warszawa" (use `suggest` with kind=location). |
| `contract_type_ids` | array<number> | No | Contract type ids (`tc`), keys from `facets` dimension contract_types. |
| `employer_id` | number | No | Restrict to one employer's offers (`eid`; the employer id from search or offer results). |
| `include_whole_poland` | boolean | No | With a city: also include offers advertised for the whole of Poland (the site's `iwhpl` switch). |
| `keyword` | string | No | Job title, skill or employer keywords (the site's `kw` box). |
| `language` | string | No | Language of the labels and summaries returned by the site. |
| `page` | number | No | 1-based page number. |
| `page_size` | number | No | Groups per page; the site accepts up to 100. |
| `position_level_ids` | array<number> | No | Position level (seniority) ids (`et`), from `dictionary` name=position_levels. |
| `radius_km` | number | No | Search radius around `city` in kilometres; the site offers 0, 10, 20, 30, 50 and 100 (default 30 when a city is given). |
| `region_ids` | array<number> | No | Voivodeship (region) ids (`r`), e.g. 7 for mazowieckie; the ids that `get_offer` reports as `workplaces[].region_id`. Not covered by `facets` or `dictionary` (the site exposes no public region table). |
| `remote` | boolean | No | true: only offers flagged as remote work (`rw`). |
| `sort` | string | No | Sort order: the site's default relevance blend (hybrid), newest first (date), best match (accuracy) or highest salary (salary). Omitted: the site default. |
| `subservice` | string | No | Pracuj.pl sub-site to search: all offers (www.pracuj.pl), IT (it.pracuj.pl), blue collar, sales or engineering. |
| `with_salary` | boolean | No | true: only offers that display a salary (`hs`). |
| `work_modes` | array<string> | No | Work mode codes (`wm`). |
| `work_schedule_ids` | array<number> | No | Work schedule ids (`ws`), keys from `facets` dimension work_schedules. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "PL",
  "language": "pl",
  "next_page": 2,
  "observed_at_ms": 1798437211328,
  "page": 1,
  "page_size": 50,
  "results": [
    {
      "ai_summary_html": "<ul><li>Masz doświadczenie w montażu i serwisie <b>systemów zabezpieczeń</b> (SSWIN, CCTV, SKD, DSO, SSP) i chcesz realizować instalacje oraz uruchomienia.</...",
      "attributes": [
        "ukrainian-friendly"
      ],
      "contract_types": [
        "Umowa o pracę"
      ],
      "description": "Twój zakres obowiązków, Montaż i uruchamianie systemów zabezpieczeń elektronicznych : SSWIN, SKD,CCTV, DSO,SSP, Konfiguracja, testowanie oraz optymalizacja d...",
      "employer": {
        "id": 20273309,
        "logo_url": "https://logos.gpcdn.pl/loga-firm/20273309/c0370000-56be-0050-4e59-08df5ff22c57_280x280.jpg",
        "name": "ADW Projekt Sp. z o. o.",
        "profile_url": "https://pracodawcy.pracuj.pl/company/20273309"
      },
      "expires_at": "2027-01-27T22:59:59Z",
      "first_published_at": "2026-12-28T05:49:21.56Z",
      "group_id": "ac390000-56be-0050-0e4d-08df64a51494",
      "last_published_at": "2026-12-28T05:49:21.56Z",
      "offers": [
        {
          "coordinates": null,
          "distance_km": null,
          "offer_id": 1005290839,
          "url": "https://www.pracuj.pl/praca/instalator-systemow-zabezpieczen-warszawa,oferta,1005290839",
          "whole_poland": false,
          "workplace": "Warszawa"
        }
      ],
      "one_click_apply": true,
      "optional_cv": true,
      "position_levels": [
        "Pracownik fizyczny / Pracowniczka fizyczna"
      ],
      "remote_work_allowed": false,
      "salary_text": null,
      "super_offer": false,
      "title": "Instalator systemów zabezpieczeń",
      "work_modes": [
        "Praca mobilna"
      ],
      "work_schedules": [
        "Pełny etat"
      ]
    }
  ],
  "subservice": "all",
  "total_groups": 32827,
  "total_offers": 43122
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].group_id` | Unique string identifier for the grouped job posting across all its location variants. |
| `results[].title` | Job title as displayed on the Pracuj.pl listing. |
| `results[].employer.name` | Name of the hiring organization or company publishing the offer. |
| `results[].offers[].offer_id` | Numeric identifier for a specific per-location variant of the posting, used to query details. |
| `results[].offers[].workplace` | City or location name where the specific job variant is based. |
| `results[].salary_text` | Display string showing the salary range and period, or null when not disclosed. |
| `results[].first_published_at` | ISO 8601 timestamp representing when the job posting was first published. |
| `results[].expires_at` | ISO 8601 timestamp indicating when the listing is scheduled to expire. |
| `total_groups` | Total count of unique posting groups matching the applied search criteria. |
| `next_page` | Page number to use in the subsequent request for pagination, or null if on the last page. |

### Notes

- Filter identifiers for parameters like categories, contract types, and position levels can be found using [pracuj-pl/facets](facets.md) or [pracuj-pl/dictionary](dictionary.md).
- Pagination is handled via 1-based indexing using `page` and `page_size` (up to 100), with the following page index indicated by `next_page`.
- Cities passed in `city` should match Pracuj.pl naming conventions, discoverable via [pracuj-pl/suggest](suggest.md).
- To retrieve full job descriptions, application links, and live posting status, pass `results[].offers[].offer_id` into [pracuj-pl/get-offer](get-offer.md).
- Data comes from Pracuj.pl and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pracuj-pl/search-offers.json`](../../../catalog/models/pracuj-pl/search-offers.json) · Store page: https://www.sandbase.ai/model/pracuj-pl/search-offers
