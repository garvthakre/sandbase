# BODACC Search Announcements API: pricing, parameters and code examples

`bodacc-fr/search-announcements` · data API · BODACC · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bodacc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bodacc-fr%2Fsearch-announcements#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search French BODACC commercial legal notices by SIREN, company name, department, or date to retrieve filing metadata, court records, and notice links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bodacc-fr%2Fsearch-announcements#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bodacc-fr%2Fsearch-announcements#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bodacc-fr/search-announcements"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bodacc-fr/search-announcements', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bodacc-fr/search-announcements", {});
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
	result, err := c.Run(ctx, "bodacc-fr/search-announcements", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bodacc-fr/search-announcements` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | City name (`ville`), text match.  |
| `sort` | string |  | Order by publication date.  |
| `type` | string |  | Announcement type (`typeavis`): initial notice, correction or cancellation.  |
| `court` | string |  | Registry court (`tribunal`), text match, e.g. 'Annecy' or 'Greffe du Tribunal de Commerce de Paris'.  |
| `limit` | number |  | Items per page (the API caps a page at 100).  |
| `siren` | string |  | 9-digit SIREN of a party (spaces tolerated). Matches the `registre` field, which lists every SIREN on the announcement (buyer and seller for a sale).  |
| `family` | string |  | Announcement family (`familleavis`). vente = sales and transfers of businesses (fonds de commerce).  |
| `offset` | number |  | Zero-based offset of the first item: pass `next_offset` from the previous page. The API refuses offset + limit above 10,000; narrow the filters (dates, department) for larger result sets.  |
| `date_to` | string |  | Latest publication date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `parution` | string |  | Bulletin issue number YYYYNNNN, e.g. 20260123. Pattern: ^[0-9]{8}$.  |
| `postcode` | string |  | Postcode (`cp`). Pattern: ^[0-9]{5}$.  |
| `date_from` | string |  | Earliest publication date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `department` | string |  | French department code (`numerodepartement`): 01-95, 2A, 2B, 971-976. Pattern: ^([0-9]{2,3}\|2A\|2B\|2a\|2b)$.  |
| `publication` | string |  | Bulletin letter (`publicationavis`).  |
| `company_name` | string |  | Full-text search on the trader name (`commercant`).  |

## Details

This API searches French commercial legal notices published in BODACC (Bulletin officiel des annonces civiles et commerciales). It accepts query parameters such as company SIREN, business name, announcement category, location, and publication date ranges. Each matching record includes decoded company details, filing metadata, court registrations, and links to the official notices.

### Use cases

- Retrieve all legal announcements concerning a specific company using its 9-digit SIREN.
- Monitor business sales and transfers (fonds de commerce) within a specific French department.
- Track mandatory annual account filings (dépôts des comptes) published across registry courts.
- Look up recent insolvency proceedings and corporate modifications by company trade name.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bodacc-fr/search-announcements" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city` | string | No | City name (`ville`), text match. |
| `company_name` | string | No | Full-text search on the trader name (`commercant`). |
| `court` | string | No | Registry court (`tribunal`), text match, e.g. 'Annecy' or 'Greffe du Tribunal de Commerce de Paris'. |
| `date_from` | string | No | Earliest publication date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `date_to` | string | No | Latest publication date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `department` | string | No | French department code (`numerodepartement`): 01-95, 2A, 2B, 971-976. Pattern: ^([0-9]{2,3}/2A/2B/2a/2b)$. |
| `family` | string | No | Announcement family (`familleavis`). vente = sales and transfers of businesses (fonds de commerce). |
| `limit` | number | No | Items per page (the API caps a page at 100). |
| `offset` | number | No | Zero-based offset of the first item: pass `next_offset` from the previous page. The API refuses offset + limit above 10,000; narrow the filters (dates, department) for larger result sets. |
| `parution` | string | No | Bulletin issue number YYYYNNNN, e.g. 20260123. Pattern: ^[0-9]{8}$. |
| `postcode` | string | No | Postcode (`cp`). Pattern: ^[0-9]{5}$. |
| `publication` | string | No | Bulletin letter (`publicationavis`). |
| `siren` | string | No | 9-digit SIREN of a party (spaces tolerated). Matches the `registre` field, which lists every SIREN on the announcement (buyer and seller for a sale). |
| `sort` | string | No | Order by publication date. |
| `type` | string | No | Announcement type (`typeavis`): initial notice, correction or cancellation. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "items": [
    {
      "act": null,
      "announcement_number": 1391,
      "city": "Saint-Joseph",
      "court": "Greffe du Tribunal Mixte de Commerce de saint-pierre",
      "department_code": "974",
      "department_name": "La Réunion",
      "establishments": [],
      "family_code": "dpc",
      "family_label": "Dépôts des comptes",
      "filing": {
        "dateCloture": "2025-06-30",
        "descriptif": "Les comptes annuels sont accompagnés d'une déclaration de confidentialité en application du premier ou deuxième alinéa de l'article L. 232-25.",
        "typeDepot": "Comptes annuels et rapports"
      },
      "general_modifications": null,
      "id": "C202602481391",
      "judgment": null,
      "miscellaneous": null,
      "parution": "20260248",
      "pdf_url": "https://www.bodacc.fr/telechargements/COMMERCIALES/PDF/C/2026/20260248/0/BODACC_C_PDF_Unitaire_20260248_01391.pdf",
      "persons": [
        {
          "acronym": null,
          "activity": null,
          "address": {
            "city": "Saint-Joseph",
            "complement": null,
            "country": null,
            "postcode": "97480",
            "street_name": "Henri Payet",
            "street_number": "12 bis",
            "street_type": "rue"
          },
          "administration": null,
          "capital": null,
          "denomination": "KROMATIC COIFFURE",
          "first_names": [],
          "kind": "legal_entity",
          "kind_code": "pm",
          "last_name": null,
          "legal_form": "Société à responsabilité limitée (à associé unique)",
          "name": "KROMATIC COIFFURE",
          "not_registered": null,
          "raw": {
            "adresseSiegeSocial": {
              "codePostal": "97480",
              "nomVoie": "Henri Payet",
              "numeroVoie": "12 bis",
              "typeVoie": "rue",
              "ville": "Saint-Joseph"
            },
            "denomination": "KROMATIC COIFFURE",
            "formeJuridique": "Société à responsabilité limitée (à associé unique)",
            "numeroImmatriculation": {
              "codeRCS": "RCS",
              "nomGreffeImmat": "Saint-Pierre de la Réunion",
              "numeroIdentification": "934 519 836"
            },
            "typePersonne": "pm"
          },
          "registration": {
            "court": "Saint-Pierre de la Réunion",
            "number": "934 519 836",
            "registry": "RCS"
          },
          "siren": "934519836",
          "usage_name": null
        }
      ],
      "postcode": "97480",
      "previous_notice": null,
      "previous_operators": [],
      "previous_owners": [],
      "publication": "C",
      "publication_date": "2026-12-26",
      "rcs_deregistration": null,
      "region_code": 4,
      "region_name": "La Réunion",
      "sale": null,
      "sirens": [
        "934519836"
      ],
      "title": "KROMATIC COIFFURE",
      "type_code": "annonce",
      "type_label": "Avis initial",
      "url": "https://www.bodacc.fr/pages/annonces-commerciales-detail/?q.id=id:C202602481391"
    }
  ],
  "limit": 20,
  "next_offset": 20,
  "observed_at_ms": 1798441438479,
  "offset": 0,
  "sort": "newest",
  "source": "bodacc.fr",
  "total_count": 51896316,
  "where": ""
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].id` | Unique notice identifier consisting of the bulletin letter, issue number, and announcement number. |
| `items[].publication_date` | Date the notice was published in the bulletin, formatted as YYYY-MM-DD. |
| `items[].family_code` | Category code of the announcement, such as 'dpc' for account filings or 'vente' for business sales. |
| `items[].court` | Commercial court registry where the act or filing was processed. |
| `items[].sirens[]` | Array of 9-digit French business registry (SIREN) numbers associated with the announcement. |
| `items[].persons[].denomination` | Registered corporate name or commercial trade name of an involved entity. |
| `items[].pdf_url` | Direct URL to download the individual announcement PDF from bodacc.fr. |
| `next_offset` | Zero-based index to provide in the offset parameter to retrieve the next page of results. |

### Notes

- Pagination is handled via `offset` and `limit`, with `limit` capped at 100 items per request.
- The maximum accessible window is 10,000 items; the API rejects requests where `offset` plus `limit` exceeds 10,000, requiring narrower filter criteria for larger datasets.
- SIREN inputs must be 9 digits (spaces tolerated), and date filters require the `YYYY-MM-DD` format.
- If the announcement identifier is already known, use [bodacc-fr/get-announcement](get-announcement.md) directly.
- Data comes from BODACC and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bodacc-fr/search-announcements.json`](../../../catalog/models/bodacc-fr/search-announcements.json) · Store page: https://www.sandbase.ai/model/bodacc-fr/search-announcements
