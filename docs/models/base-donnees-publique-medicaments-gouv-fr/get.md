# France public medicines database Get API: pricing, parameters and code examples

`base-donnees-publique-medicaments-gouv-fr/get` · data API · France public medicines database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/france-public-medicines-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=base-donnees-publique-medicaments-gouv-fr%2Fget#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After `search`, or with a CIS (`62689214`), a CIP13 from a pack or a base-donnees-publique.medicaments.gouv.fr link: is a medicine reimbursed in France and at what rate, what does a pack cost, which generics compete…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=base-donnees-publique-medicaments-gouv-fr%2Fget#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=base-donnees-publique-medicaments-gouv-fr%2Fget#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "base-donnees-publique-medicaments-gouv-fr/get", "id": "62689214"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('base-donnees-publique-medicaments-gouv-fr/get', {'id': '62689214'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("base-donnees-publique-medicaments-gouv-fr/get", {
  "id": "62689214"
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
	result, err := c.Run(ctx, "base-donnees-publique-medicaments-gouv-fr/get", sandbase.Params{
		"id": "62689214",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/base-donnees-publique-medicaments-gouv-fr/get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | A CIS code (8 digits, e.g. `62689214`), a pack's CIP13 (13 digits) or CIP7 (7 digits).  |
| `url` | string |  | A BDPM medicine page, e.g. `https://base-donnees-publique.medicaments.gouv.fr/medicament/62689214/extrait`, or an older `extrait.php?specid=` link.  |

## Details

This endpoint retrieves detailed regulatory, pricing, and clinical assessment data for a single medicine from the French public medicines database (BDPM). It accepts an 8-digit CIS code, a pack's CIP7 or CIP13 identifier, or a BDPM web URL. Returned records include marketing authorization details, active substances, pack-level presentations and pricing, supply status, and Transparency Committee (HAS) opinions.

### Use cases

- Checking whether a specific medicine presentation is approved for hospital use or reimbursed by national health insurance.
- Reviewing historical HAS SMR (clinical benefit) and ASMR (added therapeutic value) evaluation levels across different indications.
- Retrieving pricing, dispensing fees, and reimbursement rates for individual pack sizes using a CIP13 barcode.
- Verifying prescription constraints, such as hospital-only use or required physician specialty restrictions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/base-donnees-publique-medicaments-gouv-fr/get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "62689214"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | No | A CIS code (8 digits, e.g. `62689214`), a pack's CIP13 (13 digits) or CIP7 (7 digits). |
| `url` | string | No | A BDPM medicine page, e.g. `https://base-donnees-publique.medicaments.gouv.fr/medicament/62689214/extrait`, or an older `extrait.php?specid=` link. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "active_substances": [
    "PEMBROLIZUMAB"
  ],
  "assessments": [
    {
      "asmr": [
        {
          "level": "IV",
          "level_en": "minor",
          "wording": "Compte tenu :\n• de la démonstration de la supériorité de KEYTRUDA (pembrolizumab) en traitement néoadjuvant, puis en traitement adjuvant (post-chirurgie) en ..."
        }
      ],
      "date": "2026-07-08",
      "dossier_code": "CT-21786",
      "opinion_urls": [
        "https://www.has-sante.fr/jcms/p_4335940"
      ],
      "reason": "Extension d'indication",
      "reason_en": "extension of indication",
      "smr": [
        {
          "level": "Important",
          "level_en": "substantial",
          "wording": "Le service médical rendu par KEYTRUDA (pembrolizumab) 25 mg/ml, solution à diluer pour perfusion (voie IV), est important dans l’indication suivante : « en m..."
        }
      ]
    }
  ],
  "atc_code": "L01FF02",
  "authorisation_date": "2016-08-18",
  "authorisation_status": "Autorisation active",
  "authorisation_status_en": "active",
  "availability": [],
  "bdpm_alert": null,
  "bdpm_alert_en": null,
  "cis": "62689214",
  "composition": [
    {
      "element": "solution",
      "kind": "SA",
      "kind_en": "active substance",
      "link": 1,
      "strength": "25 mg",
      "strength_basis": "1 ml de solution",
      "substance": "PEMBROLIZUMAB",
      "substance_code": "80413"
    }
  ],
  "enhanced_monitoring": false,
  "eu_authorisation_number": "EU/1/15/1024",
  "form": "solution à diluer pour perfusion",
  "generic_groups": [],
  "holders": [
    "MERCK SHARP & DOHME (PAYS-BAS)"
  ],
  "license": {
    "attribution": "Source : base de données publique des médicaments (https://base-donnees-publique.medicaments.gouv.fr), mise à jour du 30/11/2026.",
    "name": "Licence Ouverte / Open Licence 1.0 (Etalab)",
    "url": "https://base-donnees-publique.medicaments.gouv.fr/docs/telechargement/licence_bdpm.pdf"
  },
  "major_therapeutic_interest": true,
  "marketing_status": "Commercialisée",
  "marketing_status_en": "marketed",
  "name": "KEYTRUDA 25 mg/mL, solution à diluer pour perfusion",
  "observed_at_ms": 1798478816452,
  "prescription_conditions": [
    "réservé à l'usage HOSPITALIER"
  ],
  "presentations": [
    {
      "approved_for_hospitals": false,
      "cip13": "3400955024316",
      "cip7": "5502431",
      "dispensing_fee_eur": null,
      "label": "1 flacon(s) en verre de 4 ml",
      "marketing_date": "2025-09-23",
      "marketing_status": "Déclaration d'arrêt de commercialisation",
      "marketing_status_en": "marketing stopped",
      "price_eur": null,
      "public_price_eur": null,
      "reimbursement_indications": null,
      "reimbursement_rates_percent": [],
      "status": "Présentation active",
      "status_en": "active"
    }
  ],
  "procedure": "Procédure centralisée",
  "procedure_en": "centralised (EU)",
  "routes": [
    "intraveineuse"
  ],
  "source_files": [
    {
      "name": "CIS_bdpm.txt",
      "updated_at": "2026-11-30",
      "url": "https://base-donnees-publique.medicaments.gouv.fr/download/file/CIS_bdpm.txt"
    }
  ],
  "source_updated_at": "2026-11-30",
  "source_url": "https://base-donnees-publique.medicaments.gouv.fr/medicament/62689214/extrait"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `cis` | The 8-digit Code Identifiant de Spécialité identifying the medicine in the BDPM database. |
| `authorisation_status` | The regulatory status of the marketing authorization in French, with an English translation in `authorisation_status_en`. |
| `composition[].strength` | The quantity of the substance per measurement unit, such as '25 mg'. |
| `prescription_conditions[]` | Text strings outlining the dispensing, prescription, or monitoring conditions required for the drug. |
| `presentations[].cip13` | The 13-digit standard packaging code (CIP13) for the specific presentation. |
| `presentations[].price_eur` | The base manufacturer or regulated price of the presentation in euros, or null if unlisted. |
| `assessments[].smr[].level` | The clinical benefit level (Service Médical Rendu) assigned by the HAS Transparency Committee, such as 'Important' or 'Insuffisant'. |
| `assessments[].asmr[].level` | The added therapeutic value tier (Amélioration du Service Médical Rendu), typically expressed as Roman numerals from I to V. |
| `major_therapeutic_interest` | Boolean flag indicating whether the drug is classified as a medicine of major therapeutic interest (MITM). |

### Notes

- You must query using either the `id` field (CIS, CIP7, or CIP13) or the direct `url` field from the BDPM portal.
- If you only possess a brand name or active substance, find the corresponding identifier first using [base-donnees-publique-medicaments-gouv-fr/search](search.md).
- French strings are provided verbatim alongside normalized English equivalents (such as `_en` suffixes) for statuses and evaluation ratings.
- If a CIS has been deregistered from the active BDPM catalogue, the response indicates whether historical evaluation data remains accessible via [base-donnees-publique-medicaments-gouv-fr/assessments](assessments.md).
- Data comes from France public medicines database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/base-donnees-publique-medicaments-gouv-fr/get.json`](../../../catalog/models/base-donnees-publique-medicaments-gouv-fr/get.json) · Store page: https://www.sandbase.ai/model/base-donnees-publique-medicaments-gouv-fr/get
