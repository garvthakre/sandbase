# BODACC Announcement Details API: pricing, parameters and code examples

`bodacc-fr/get-announcement` · data API · BODACC · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bodacc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bodacc-fr%2Fget-announcement#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When an announcement id or bodacc.fr detail URL is known (from search_announcements or a citation) and the full record is needed.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bodacc-fr%2Fget-announcement#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bodacc-fr%2Fget-announcement#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bodacc-fr/get-announcement", "id": "C202602481391"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bodacc-fr/get-announcement', {'id': 'C202602481391'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bodacc-fr/get-announcement", {
  "id": "C202602481391"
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
	result, err := c.Run(ctx, "bodacc-fr/get-announcement", sandbase.Params{
		"id": "C202602481391",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bodacc-fr/get-announcement` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | BODACC announcement id: bulletin letter + issue + announcement number, e.g. A202601231414 (case-insensitive).  |
| `url` | string |  | Detail page URL https://www.bodacc.fr/pages/annonces-commerciales-detail/?q.id=id:A202601231414 (alternative to id).  |

## Details

This API retrieves the full details of a specific French BODACC commercial announcement. It accepts either a standardized BODACC announcement identifier or a direct detail page URL. The returned payload includes bulletin metadata, court details, involved entities, registered addresses, and related legal sub-documents.

### Use cases

- Fetch the complete filing details and confidentiality status for a company's annual financial accounts.
- Look up court rulings and judgments associated with collective insolvency proceedings.
- Retrieve official legal notice PDFs for documentation and compliance archives.
- Extract buyer, seller, and establishment details from published business transfer announcements.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bodacc-fr/get-announcement" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "C202602481391"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | No | BODACC announcement id: bulletin letter + issue + announcement number, e.g. A202601231414 (case-insensitive). |
| `url` | string | No | Detail page URL https://www.bodacc.fr/pages/annonces-commerciales-detail/?q.id=id:A202601231414 (alternative to id). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "announcement": {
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
  },
  "observed_at_ms": 1798442837106,
  "source": "bodacc.fr"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `announcement.id` | Unique BODACC announcement identifier composed of the bulletin letter, issue, and announcement number (e.g., C202602481391). |
| `announcement.court` | Name of the commercial court registry where the announcement was filed. |
| `announcement.family_label` | Human-readable category label for the notice, such as 'Dépôts des comptes'. |
| `announcement.filing.dateCloture` | Accounting period end date associated with the filing, in YYYY-MM-DD format. |
| `announcement.pdf_url` | Direct URL to download the official PDF page of the notice from bodacc.fr. |
| `announcement.persons[].siren` | 9-digit SIREN registration number identifying the legal entity or person. |
| `announcement.persons[].registration.court` | Commercial court where the person or entity is registered in the RCS. |
| `announcement.publication_date` | Date the notice was published in the bulletin, formatted as YYYY-MM-DD. |
| `announcement.sirens[]` | List of 9-digit SIREN identifiers associated with all entities in the announcement. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the record was retrieved. |

### Notes

- You can supply either `id` (case-insensitive) or `url`; only one parameter is required to identify the notice.
- Notice identifiers can be discovered across multiple criteria using [bodacc-fr/search-announcements](search-announcements.md).
- Sub-documents like `filing`, `judgment`, `act`, and `sale` are conditionally populated depending on the announcement's category, returning null when not applicable.
- Data comes from BODACC and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bodacc-fr/get-announcement.json`](../../../catalog/models/bodacc-fr/get-announcement.json) · Store page: https://www.sandbase.ai/model/bodacc-fr/get-announcement
