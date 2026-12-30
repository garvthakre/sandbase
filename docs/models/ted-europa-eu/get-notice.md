# TED (Tenders Electronic Daily) Get Notice API: pricing, parameters and code examples

`ted-europa-eu/get-notice` · data API · TED (Tenders Electronic Daily) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ted-tenders-electronic-daily.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ted-europa-eu%2Fget-notice#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_notices, or when a user gives a TED publication number or pastes a ted.europa.eu/…/notice/… link.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ted-europa-eu%2Fget-notice#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ted-europa-eu%2Fget-notice#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ted-europa-eu/get-notice", "publication_number": "674225-2026"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ted-europa-eu/get-notice', {'publication_number': '674225-2026'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ted-europa-eu/get-notice", {
  "publication_number": "674225-2026"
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
	result, err := c.Run(ctx, "ted-europa-eu/get-notice", sandbase.Params{
		"publication_number": "674225-2026",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ted-europa-eu/get-notice` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A ted.europa.eu notice link: /{lang}/notice/-/detail/{number} or /{lang}/notice/{number}/pdf\|xml\|html.  |
| `extra_fields` | array |  | Additional TED field names to return raw under `extra` (see the field list in TED's API documentation), e.g. winner-size, received-submissions-type-val. An unknown name is invalid_input.  |
| `publication_number` | string |  | TED publication number NUMBER-YEAR, e.g. 674225-2026. Pattern: ^\s*[0-9]{1,8}-[0-9]{4}\s*$.  |

## Details

This API retrieves complete metadata for a single European public procurement notice published on Tenders Electronic Daily (TED), including expired notices. It accepts either a standardized TED publication number or a direct ted.europa.eu notice URL. The returned payload provides comprehensive contract details, buyer information, procedure types, CPV codes, lot structures, and links to official notice documents in all available languages.

### Use cases

- Fetch the complete specification, lots, and buyer details for a notice discovered via search.
- Resolve a pasted ted.europa.eu notice URL into structured JSON data.
- Track contract award decisions, winners, and total values for closed tenders.
- Retrieve direct URLs for notice XML, PDF, and HTML assets across all official EU languages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ted-europa-eu/get-notice" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"publication_number": "674225-2026"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `extra_fields` | array<string> | No | Additional TED field names to return raw under `extra` (see the field list in TED's API documentation), e.g. winner-size, received-submissions-type-val. An unknown name is invalid_input. |
| `publication_number` | string | No | TED publication number NUMBER-YEAR, e.g. 674225-2026. Pattern: ^\s*[0-9]{1,8}-[0-9]{4}\s*$. |
| `url` | string | No | A ted.europa.eu notice link: /{lang}/notice/-/detail/{number} or /{lang}/notice/{number}/pdf/xml/html. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": {
    "licence": "Commission reuse policy (Decision 2011/833/EU); editorial content CC BY 4.0",
    "licence_url": "https://ted.europa.eu/en/legal-notice#copyright",
    "text": "© European Union, https://ted.europa.eu"
  },
  "buyer_cities": [
    "Düsseldorf"
  ],
  "buyer_countries": [
    "DEU"
  ],
  "buyer_legal_types": [
    "body-pl-ra"
  ],
  "buyer_name_language": "deu",
  "buyer_names": [
    "Ministerium für Landwirtschaft und Verbraucherschutz NRW"
  ],
  "buyer_websites": [
    "http://www.mlv.nrw.de"
  ],
  "change_description": null,
  "contract_nature": "services",
  "cpv_codes": [
    "79950000"
  ],
  "deadline": null,
  "deadline_dates": [],
  "deadline_time": null,
  "description": "Realisierung eines NRW Firmengemeinschaftsstandes für die Biofach 2027, optional für 2028 (siehe Anlage Leistungsbeschreibung)",
  "description_language": "deu",
  "dispatch_date": "2026-09-29",
  "document_urls": [],
  "estimated_value": null,
  "estimated_value_currency": null,
  "estimated_value_scope": null,
  "extra": null,
  "form_type": "result",
  "framework_agreement": [
    "fa-wo-rc"
  ],
  "legal_basis": [
    "32014L0024"
  ],
  "links": {
    "html": "https://ted.europa.eu/en/notice/-/detail/674225-2026",
    "language": "ENG",
    "pdf": "https://ted.europa.eu/en/notice/674225-2026/pdf",
    "xml": "https://ted.europa.eu/en/notice/674225-2026/xml"
  },
  "links_by_language": {
    "html": {
      "BUL": "https://ted.europa.eu/bg/notice/-/detail/674225-2026",
      "CES": "https://ted.europa.eu/cs/notice/-/detail/674225-2026",
      "DAN": "https://ted.europa.eu/da/notice/-/detail/674225-2026",
      "DEU": "https://ted.europa.eu/de/notice/-/detail/674225-2026",
      "ELL": "https://ted.europa.eu/el/notice/-/detail/674225-2026",
      "ENG": "https://ted.europa.eu/en/notice/-/detail/674225-2026",
      "EST": "https://ted.europa.eu/et/notice/-/detail/674225-2026",
      "FIN": "https://ted.europa.eu/fi/notice/-/detail/674225-2026",
      "FRA": "https://ted.europa.eu/fr/notice/-/detail/674225-2026",
      "GLE": "https://ted.europa.eu/ga/notice/-/detail/674225-2026",
      "HRV": "https://ted.europa.eu/hr/notice/-/detail/674225-2026",
      "HUN": "https://ted.europa.eu/hu/notice/-/detail/674225-2026",
      "ITA": "https://ted.europa.eu/it/notice/-/detail/674225-2026",
      "LAV": "https://ted.europa.eu/lv/notice/-/detail/674225-2026",
      "LIT": "https://ted.europa.eu/lt/notice/-/detail/674225-2026",
      "MLT": "https://ted.europa.eu/mt/notice/-/detail/674225-2026",
      "NLD": "https://ted.europa.eu/nl/notice/-/detail/674225-2026",
      "POL": "https://ted.europa.eu/pl/notice/-/detail/674225-2026",
      "POR": "https://ted.europa.eu/pt/notice/-/detail/674225-2026",
      "RON": "https://ted.europa.eu/ro/notice/-/detail/674225-2026",
      "SLK": "https://ted.europa.eu/sk/notice/-/detail/674225-2026",
      "SLV": "https://ted.europa.eu/sl/notice/-/detail/674225-2026",
      "SPA": "https://ted.europa.eu/es/notice/-/detail/674225-2026",
      "SWE": "https://ted.europa.eu/sv/notice/-/detail/674225-2026"
    },
    "htmlDirect": {
      "BUL": "https://ted.europa.eu/bg/notice/674225-2026/html",
      "CES": "https://ted.europa.eu/cs/notice/674225-2026/html",
      "DAN": "https://ted.europa.eu/da/notice/674225-2026/html",
      "DEU": "https://ted.europa.eu/de/notice/674225-2026/html",
      "ELL": "https://ted.europa.eu/el/notice/674225-2026/html",
      "ENG": "https://ted.europa.eu/en/notice/674225-2026/html",
      "EST": "https://ted.europa.eu/et/notice/674225-2026/html",
      "FIN": "https://ted.europa.eu/fi/notice/674225-2026/html",
      "FRA": "https://ted.europa.eu/fr/notice/674225-2026/html",
      "GLE": "https://ted.europa.eu/ga/notice/674225-2026/html",
      "HRV": "https://ted.europa.eu/hr/notice/674225-2026/html",
      "HUN": "https://ted.europa.eu/hu/notice/674225-2026/html",
      "ITA": "https://ted.europa.eu/it/notice/674225-2026/html",
      "LAV": "https://ted.europa.eu/lv/notice/674225-2026/html",
      "LIT": "https://ted.europa.eu/lt/notice/674225-2026/html",
      "MLT": "https://ted.europa.eu/mt/notice/674225-2026/html",
      "NLD": "https://ted.europa.eu/nl/notice/674225-2026/html",
      "POL": "https://ted.europa.eu/pl/notice/674225-2026/html",
      "POR": "https://ted.europa.eu/pt/notice/674225-2026/html",
      "RON": "https://ted.europa.eu/ro/notice/674225-2026/html",
      "SLK": "https://ted.europa.eu/sk/notice/674225-2026/html",
      "SLV": "https://ted.europa.eu/sl/notice/674225-2026/html",
      "SPA": "https://ted.europa.eu/es/notice/674225-2026/html",
      "SWE": "https://ted.europa.eu/sv/notice/674225-2026/html"
    },
    "pdf": {
      "BUL": "https://ted.europa.eu/bg/notice/674225-2026/pdf",
      "CES": "https://ted.europa.eu/cs/notice/674225-2026/pdf",
      "DAN": "https://ted.europa.eu/da/notice/674225-2026/pdf",
      "DEU": "https://ted.europa.eu/de/notice/674225-2026/pdf",
      "ELL": "https://ted.europa.eu/el/notice/674225-2026/pdf",
      "ENG": "https://ted.europa.eu/en/notice/674225-2026/pdf",
      "EST": "https://ted.europa.eu/et/notice/674225-2026/pdf",
      "FIN": "https://ted.europa.eu/fi/notice/674225-2026/pdf",
      "FRA": "https://ted.europa.eu/fr/notice/674225-2026/pdf",
      "GLE": "https://ted.europa.eu/ga/notice/674225-2026/pdf",
      "HRV": "https://ted.europa.eu/hr/notice/674225-2026/pdf",
      "HUN": "https://ted.europa.eu/hu/notice/674225-2026/pdf",
      "ITA": "https://ted.europa.eu/it/notice/674225-2026/pdf",
      "LAV": "https://ted.europa.eu/lv/notice/674225-2026/pdf",
      "LIT": "https://ted.europa.eu/lt/notice/674225-2026/pdf",
      "MLT": "https://ted.europa.eu/mt/notice/674225-2026/pdf",
      "NLD": "https://ted.europa.eu/nl/notice/674225-2026/pdf",
      "POL": "https://ted.europa.eu/pl/notice/674225-2026/pdf",
      "POR": "https://ted.europa.eu/pt/notice/674225-2026/pdf",
      "RON": "https://ted.europa.eu/ro/notice/674225-2026/pdf",
      "SLK": "https://ted.europa.eu/sk/notice/674225-2026/pdf",
      "SLV": "https://ted.europa.eu/sl/notice/674225-2026/pdf",
      "SPA": "https://ted.europa.eu/es/notice/674225-2026/pdf",
      "SWE": "https://ted.europa.eu/sv/notice/674225-2026/pdf"
    },
    "pdfs": {
      "DEU": "https://ted.europa.eu/de/notice/674225-2026/pdfs"
    },
    "xml": {
      "MUL": "https://ted.europa.eu/en/notice/674225-2026/xml"
    }
  },
  "lot_ids": [
    "LOT-0001"
  ],
  "lot_titles": [
    "Realisierung eines NRW Firmengemeinschaftsstandes für die Biofach 2027, optional für 2028"
  ],
  "main_cpv": "79950000",
  "modification_description": null,
  "modified_notice_identifiers": [],
  "notice_category": "award",
  "notice_identifier": "7d3e78e0-d3f6-427f-bd89-cf4780aba549",
  "notice_subtype": "29",
  "notice_type": "can-standard",
  "notice_version": "1",
  "observed_at_ms": 1798442257738,
  "official_languages": [
    "DEU"
  ],
  "performance_cities": [
    "Nürnberg"
  ],
  "performance_countries": [
    "DEU"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `publication_number` | The unique TED notice publication number formatted as NUMBER-YEAR. |
| `buyer_names[]` | Official names of the contracting authorities or entities purchasing the services, works, or supplies. |
| `cpv_codes[]` | Common Procurement Vocabulary numeric classification codes identifying the subject of the contract. |
| `form_type` | The stage or administrative category of the notice, such as 'result' for contract awards or 'competition' for active tenders. |
| `notice_type` | Standardized identifier indicating the specific notice schema and purpose, such as 'can-standard' for standard contract award notices. |
| `procedure_type` | The procurement procedure used by the buyer, such as 'open', 'restricted', or 'negotiated'. |
| `lot_ids[]` | Identifier strings assigned to distinct subdivisions or lots within the procurement procedure. |
| `links_by_language.pdf` | Map of official 3-letter ISO language codes to direct PDF download URLs for the published notice. |
| `extra` | Object containing unmapped raw TED fields requested via the extra_fields input parameter, or null if omitted. |

### Notes

- Queries must supply either a `publication_number` matching the pattern `^[0-9]{1,8}-[0-9]{4}$` or a valid `url` from ted.europa.eu.
- You can request specific unparsed TED data attributes using the `extra_fields` array; specifying an unknown field name results in an invalid input error.
- If a requested notice does not exist or the publication number is unrecognized, the API returns a not found status.
- Use [ted-europa-eu/search-notices](search-notices.md) to find relevant publication numbers across European public contracts before fetching notice details.
- Data comes from TED (Tenders Electronic Daily) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ted-europa-eu/get-notice.json`](../../../catalog/models/ted-europa-eu/get-notice.json) · Store page: https://www.sandbase.ai/model/ted-europa-eu/get-notice
