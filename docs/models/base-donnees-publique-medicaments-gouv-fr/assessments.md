# France public medicines database Assessments API: pricing, parameters and code examples

`base-donnees-publique-medicaments-gouv-fr/assessments` · data API · France public medicines database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/france-public-medicines-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=base-donnees-publique-medicaments-gouv-fr%2Fassessments#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For HAS ratings across medicines: "which drugs got ASMR I to III in 2026", "which medicines were rated SMR insuffisant last year", "every HAS opinion on pembrolizumab".

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=base-donnees-publique-medicaments-gouv-fr%2Fassessments#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=base-donnees-publique-medicaments-gouv-fr%2Fassessments#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "base-donnees-publique-medicaments-gouv-fr/assessments"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('base-donnees-publique-medicaments-gouv-fr/assessments', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("base-donnees-publique-medicaments-gouv-fr/assessments", {});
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
	result, err := c.Run(ctx, "base-donnees-publique-medicaments-gouv-fr/assessments", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/base-donnees-publique-medicaments-gouv-fr/assessments` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Entries per page; each carries the full HAS wording.  |
| `query` | string |  | A medicine name or active substance of at least 3 letters (`ozempic`, `sémaglutide`, `pembrolizumab`; accents and case ignored), or an 8-digit CIS code. Text matches the start of a word, then anywhere, in names and…  |
| `offset` | number |  | `next_offset` from the previous page; repeat the same filters with it.  |
| `to_date` | string |  | Latest opinion date, inclusive: `YYYY`, `YYYY-MM` (the whole month) or `YYYY-MM-DD`. Pattern: ^[0-9]{4}(-[0-9]{2}(-[0-9]{2})?)?$.  |
| `from_date` | string |  | Earliest opinion date: `YYYY`, `YYYY-MM` or `YYYY-MM-DD`. Pattern: ^[0-9]{4}(-[0-9]{2}(-[0-9]{2})?)?$.  |
| `smr_levels` | array |  | Keep opinions with at least one SMR at one of these levels; conditional levels count as their level.  |
| `asmr_levels` | array |  | Keep opinions with at least one ASMR at one of these levels, e.g. `["I", "II", "III"]` for a real improvement; `V` includes `V dans l'attente de données`.  |

## Details

This API retrieves Haute Autorité de Santé (HAS) Transparency Committee evaluation opinions recorded in the French public medicines database (BDPM) since 2002. It returns dossier codes, evaluation dates, evaluation reasons, full SMR and ASMR rating texts, and associated medicine CIS codes. Queries can be filtered by medicine identifier or text, date ranges, SMR levels, and ASMR levels.

### Use cases

- Identify all medicines that received an ASMR rating between I and III within a specific calendar year.
- Find pharmaceutical products rated with an insufficient medical benefit (SMR insuffisant) across recent evaluations.
- Retrieve the complete historical list of HAS Transparency Committee opinions for a specific active substance like pembrolizumab.
- Access direct links to published HAS opinion documents on has-sante.fr using national dossier identifiers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/base-donnees-publique-medicaments-gouv-fr/assessments" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asmr_levels` | array<string> | No | Keep opinions with at least one ASMR at one of these levels, e.g. `["I", "II", "III"]` for a real improvement; `V` includes `V dans l'attente de données`. |
| `from_date` | string | No | Earliest opinion date: `YYYY`, `YYYY-MM` or `YYYY-MM-DD`. Pattern: ^[0-9]{4}(-[0-9]{2}(-[0-9]{2})?)?$. |
| `limit` | number | No | Entries per page; each carries the full HAS wording. |
| `offset` | number | No | `next_offset` from the previous page; repeat the same filters with it. |
| `query` | string | No | A medicine name or active substance of at least 3 letters (`ozempic`, `sémaglutide`, `pembrolizumab`; accents and case ignored), or an 8-digit CIS code. Text matches the start of a word, then anywhere, in names and active substances. Only medicines still in the BDPM match text; opinions on others are found by CIS or date. |
| `smr_levels` | array<string> | No | Keep opinions with at least one SMR at one of these levels; conditional levels count as their level. |
| `to_date` | string | No | Latest opinion date, inclusive: `YYYY`, `YYYY-MM` (the whole month) or `YYYY-MM-DD`. Pattern: ^[0-9]{4}(-[0-9]{2}(-[0-9]{2})?)?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asmr_levels": [],
  "assessments": [
    {
      "asmr": [
        {
          "level": "V",
          "level_en": "no improvement",
          "wording": "Compte tenu :\n• des données issues d’une étude (CABL001X2101) de phase précoce (phase I), non comparative conçue comme une étude de recherche de dose dont l’..."
        }
      ],
      "date": "2026-11-18",
      "dossier_code": "CT-21938",
      "medicines": [
        {
          "cis": "61678503",
          "name": null,
          "source_url": null
        }
      ],
      "opinion_urls": [],
      "reason": "Inscription (CT)",
      "reason_en": "inclusion",
      "smr": [
        {
          "level": "Modéré conditionnel",
          "level_en": "moderate, conditional",
          "wording": "Le service médical rendu par SCEMBLIX (asciminib) 40 mg et 100 mg, comprimé pelliculé, est modéré dans l’indication de l’AMM.\nLa Commission conditionne le ma..."
        }
      ],
      "source_url": "https://base-donnees-publique.medicaments.gouv.fr/telechargement"
    }
  ],
  "from_date": null,
  "license": {
    "attribution": "Source : base de données publique des médicaments (https://base-donnees-publique.medicaments.gouv.fr), mise à jour du 30/11/2026.",
    "name": "Licence Ouverte / Open Licence 1.0 (Etalab)",
    "url": "https://base-donnees-publique.medicaments.gouv.fr/docs/telechargement/licence_bdpm.pdf"
  },
  "limit": 10,
  "next_offset": 10,
  "observed_at_ms": 1798476263394,
  "offset": 0,
  "query": null,
  "smr_levels": [],
  "source_files": [
    {
      "name": "CIS_HAS_SMR_bdpm.txt",
      "updated_at": "2026-11-30",
      "url": "https://base-donnees-publique.medicaments.gouv.fr/download/file/CIS_HAS_SMR_bdpm.txt"
    }
  ],
  "source_updated_at": "2026-11-30",
  "source_url": "https://base-donnees-publique.medicaments.gouv.fr/telechargement",
  "to_date": null,
  "total_count": 8859
}
```

### Response fields

| Field | Meaning |
|---|---|
| `assessments[].dossier_code` | The HAS evaluation dossier identifier, formatted as a code such as CT-21938. |
| `assessments[].date` | The date the Transparency Committee adopted the opinion, in YYYY-MM-DD format. |
| `assessments[].reason` | The administrative context for the evaluation in French, such as Inscription (CT) or Extension d'indication. |
| `assessments[].reason_en` | The English translation of the evaluation context, such as inclusion or extension of indication. |
| `assessments[].smr[].level` | The French assessment level for SMR (Service Médical Rendu), indicating the clinical benefit level. |
| `assessments[].smr[].wording` | The full text justification provided by the committee for the SMR conclusion. |
| `assessments[].asmr[].level` | The Roman numeral scale level (I to V) for ASMR (Amélioration du Service Médical Rendu), evaluating added therapeutic value. |
| `assessments[].medicines[].cis` | The 8-digit national medicine code (Code Identifiant de Spécialité) assigned to the product. |
| `assessments[].opinion_urls[]` | Direct URLs to the published assessment opinion documents on the has-sante.fr portal. |
| `total_count` | Total number of assessment records matching the supplied query and filter parameters. |

### Notes

- Dates for `from_date` and `to_date` accept partial or full patterns formatted as `YYYY`, `YYYY-MM`, or `YYYY-MM-DD`.
- Results are returned in reverse chronological order and paginated using `offset` and `limit`, with `next_offset` providing the starting position for the subsequent page.
- Text search in `query` requires at least 3 characters and only matches medicines actively registered in the BDPM; older withdrawn medicines must be queried using their 8-digit CIS code.
- For full pack presentations, pricing, and active reimbursement percentages for a matched CIS code, use [base-donnees-publique-medicaments-gouv-fr/get](get.md).
- Data comes from France public medicines database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/base-donnees-publique-medicaments-gouv-fr/assessments.json`](../../../catalog/models/base-donnees-publique-medicaments-gouv-fr/assessments.json) · Store page: https://www.sandbase.ai/model/base-donnees-publique-medicaments-gouv-fr/assessments
