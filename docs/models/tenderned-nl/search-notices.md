# TenderNed Search Notices API: pricing, parameters and code examples

`tenderned-nl/search-notices` · data API · TenderNed · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tenderned.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tenderned-nl%2Fsearch-notices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tenderned-nl%2Fsearch-notices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tenderned-nl%2Fsearch-notices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tenderned-nl/search-notices", "query": "Softwarebroker"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tenderned-nl/search-notices', {'query': 'Softwarebroker'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tenderned-nl/search-notices", {
  "query": "Softwarebroker"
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
	result, err := c.Run(ctx, "tenderned-nl/search-notices", sandbase.Params{
		"query": "Softwarebroker",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tenderned-nl/search-notices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Zero-based page index.  |
| `sort` | string |  | `relevance` only orders meaningfully with a `query`.  |
| `query` | string |  | Free-text keyword search (`search=`).  |
| `scope` | array |  | EU europees (above EU threshold) or NL nationaal.  |
| `cpv_codes` | array |  | CPV codes with check digit, e.g. `72000000-5`.  |
| `page_size` | number |  | Rows per page; the site rejects more than 100.  |
| `closing_to` | string |  | Closing date upper bound `YYYY-MM-DD`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `nuts_codes` | array |  | NUTS codes, e.g. `NL32B`; vocabulary from list_nuts_codes.  |
| `procedures` | array |  | Procedure codes as used by the site (OPE openbaar, NOP niet-openbaar, CCD concurrentiegerichte dialoog, OMB onderhandeling met bekendmaking, OZB onderhandeling zonder bekendmaking, OHP onderhands, OH, INP…  |
| `closing_from` | string |  | Closing date lower bound `YYYY-MM-DD`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `continuation` | string |  | `next_page` of a previous call, as a string; overrides `page`. Pattern: ^[0-9]{1,6}$.  |
| `published_to` | string |  | Publication date upper bound `YYYY-MM-DD` (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `authority_ids` | array |  | Contracting authority ids from lookup_contracting_authorities.  |
| `closing_preset` | string |  | Closing date preset: VDG today, MRN tomorrow, KM7 next 7 days, KM30 next 30 days, VMN this month, TKM next month, ONB unknown. Mutually exclusive with closing_from/closing_to.  |
| `contract_types` | array |  | D diensten (services), L leveringen (supplies), W werken (works).  |
| `published_from` | string |  | Publication date lower bound `YYYY-MM-DD` (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `authority_types` | array |  | eForms buyer legal type codes as the site expects them (lowercase): cga central government, ra regional authority, body-pl body governed by public law, pub-undert public undertaking, ...  |
| `contract_natures` | array |  | Aard van de opdracht: OOP overheidsopdracht, OPD ontwerpwedstrijd, RAA raamovereenkomst, ERK erkenningsregeling, CCO concessie, PRV prijsvraag, IDY dynamisch aankoopsysteem.  |
| `published_preset` | string |  | Publication date preset: VDG today, GST yesterday, AF7 last 7 days, AF30 last 30 days. Mutually exclusive with published_from/published_to.  |
| `publication_types` | array |  | VAK vooraankondiging (prior information), AAO aankondiging opdracht (contract notice), AGO gegunde opdracht (award), REC rectificatie, MAC marktconsultatie, VBE vrijwillige transparantie vooraf, AAW wijziging…  |

## Details

This API searches public procurement notices published on TenderNed, including contract notices, awards, rectifications, and market consultations. It accepts filters such as keywords, publication and closing dates, CPV and NUTS codes, procedure types, and contracting authority IDs. The response contains a paginated list of notice summaries along with total match counts and pagination metadata.

### Use cases

- Discover newly published Dutch public procurement opportunities by keyword or CPV classification.
- Track recently awarded contracts and winning conditions across specific municipalities or government bodies.
- Monitor closing deadlines for active tenders across specific regions using NUTS code filters.
- Collect procedure and publication identifiers to retrieve full documentation and Q&A threads.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tenderned-nl/search-notices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Softwarebroker"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `authority_ids` | array<string> | No | Contracting authority ids from lookup_contracting_authorities. |
| `authority_types` | array<string> | No | eForms buyer legal type codes as the site expects them (lowercase): cga central government, ra regional authority, body-pl body governed by public law, pub-undert public undertaking, ... |
| `closing_from` | string | No | Closing date lower bound `YYYY-MM-DD`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `closing_preset` | string | No | Closing date preset: VDG today, MRN tomorrow, KM7 next 7 days, KM30 next 30 days, VMN this month, TKM next month, ONB unknown. Mutually exclusive with closing_from/closing_to. |
| `closing_to` | string | No | Closing date upper bound `YYYY-MM-DD`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `continuation` | string | No | `next_page` of a previous call, as a string; overrides `page`. Pattern: ^[0-9]{1,6}$. |
| `contract_natures` | array<string> | No | Aard van de opdracht: OOP overheidsopdracht, OPD ontwerpwedstrijd, RAA raamovereenkomst, ERK erkenningsregeling, CCO concessie, PRV prijsvraag, IDY dynamisch aankoopsysteem. |
| `contract_types` | array<string> | No | D diensten (services), L leveringen (supplies), W werken (works). |
| `cpv_codes` | array<string> | No | CPV codes with check digit, e.g. `72000000-5`. |
| `nuts_codes` | array<string> | No | NUTS codes, e.g. `NL32B`; vocabulary from list_nuts_codes. |
| `page` | number | No | Zero-based page index. |
| `page_size` | number | No | Rows per page; the site rejects more than 100. |
| `procedures` | array<string> | No | Procedure codes as used by the site (OPE openbaar, NOP niet-openbaar, CCD concurrentiegerichte dialoog, OMB onderhandeling met bekendmaking, OZB onderhandeling zonder bekendmaking, OHP onderhands, OH, INP innovatiepartnerschap, CA, APM, APE). |
| `publication_types` | array<string> | No | VAK vooraankondiging (prior information), AAO aankondiging opdracht (contract notice), AGO gegunde opdracht (award), REC rectificatie, MAC marktconsultatie, VBE vrijwillige transparantie vooraf, AAW wijziging (modification). Note the site's own UI adds VBE whenever AAO is selected; this function sends exactly what you pass. |
| `published_from` | string | No | Publication date lower bound `YYYY-MM-DD` (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `published_preset` | string | No | Publication date preset: VDG today, GST yesterday, AF7 last 7 days, AF30 last 30 days. Mutually exclusive with published_from/published_to. |
| `published_to` | string | No | Publication date upper bound `YYYY-MM-DD` (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `query` | string | No | Free-text keyword search (`search=`). |
| `scope` | array<string> | No | EU europees (above EU threshold) or NL nationaal. |
| `sort` | string | No | `relevance` only orders meaningfully with a `query`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "country": "NL",
  "filters": {},
  "has_next": true,
  "language": "nl",
  "next_page": 1,
  "notices": [
    {
      "closing_date": "2026-10-27T12:00:00",
      "contract_type": {
        "code": "D",
        "label": "Diensten"
      },
      "contracting_authority": "Gemeente Midden-Delfland",
      "days_until_closing": -62,
      "description": "De doelstelling van deze aanbesteding is het selecteren en contracteren van één (1) Opdrachtnemer die verantwoordelijk is voor het leveren van licenties en/o...",
      "digital": true,
      "duration": null,
      "early_termination": false,
      "eforms_amendment": false,
      "european": true,
      "external_platform": null,
      "form": {
        "code": "EF29",
        "label": "Aankondiging gegunde opdracht - algemene richtlijn, standaardregeling"
      },
      "market_consultation_closing_date": "2026-10-27",
      "procedure": {
        "code": "OPE",
        "label": "Openbaar"
      },
      "procedure_id": 605774,
      "publication_date": "2026-12-20",
      "publication_id": "454716",
      "publication_type": {
        "code": "AGO",
        "label": "Aankondiging gegunde opdracht"
      },
      "relevance_score": null,
      "source_url": "https://www.tenderned.nl/aankondigingen/overzicht/454716",
      "status": {
        "code": "PUB",
        "label": "Gepubliceerd"
      },
      "title": "Europees openbare aanbesteding 'Softwarebroker'"
    }
  ],
  "observed_at_ms": 1798476669373,
  "page": 0,
  "page_size": 20,
  "query": "Softwarebroker",
  "sort": "publication_date",
  "source_url": "https://www.tenderned.nl/aankondigingen/overzicht?q=Softwarebroker",
  "time_zone": "Europe/Amsterdam",
  "total_count": 215,
  "total_pages": 11
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of procurement notices matching the search criteria across all pages. |
| `has_next` | Boolean flag indicating whether additional pages of results are available. |
| `next_page` | Zero-based index of the next page to fetch, or null if no further pages exist. |
| `notices[].publication_id` | Unique string identifier for the specific notice publication. |
| `notices[].procedure_id` | Numeric identifier (kenmerk) that links all publications belonging to the same tender procedure. |
| `notices[].title` | Official title of the tender notice. |
| `notices[].contracting_authority` | Name of the government organization or buying authority issuing the tender. |
| `notices[].publication_type.code` | Short code designating the notice type, such as AGO for an award notice or AAO for a contract notice. |
| `notices[].closing_date` | Submission deadline timestamp formatted as ISO 8601 (YYYY-MM-DDTHH:MM:SS). |
| `notices[].european` | Boolean indicating whether the procurement is published above EU thresholds (European scope). |

### Notes

- Without explicit date parameters, queries search the complete archive back to 2015; use published_preset set to 'AF30' for a standard 30-day window.
- Date presets (like 'VDG' or 'AF7') are mutually exclusive with absolute date range filters (published_from/published_to or closing_from/closing_to).
- Pagination is zero-indexed with page_size capped at 100 rows per request; pass next_page into the continuation field to fetch subsequent pages.
- Use the returned publication_id with [tenderned-nl/get-notice](get-notice.md) and [tenderned-nl/get-notice-documents](get-notice-documents.md) to inspect detailed notice terms and files.
- Data comes from TenderNed and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tenderned-nl/search-notices.json`](../../../catalog/models/tenderned-nl/search-notices.json) · Store page: https://www.sandbase.ai/model/tenderned-nl/search-notices
