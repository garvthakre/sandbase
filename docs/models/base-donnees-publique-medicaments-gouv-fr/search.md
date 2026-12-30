# France public medicines database Search API: pricing, parameters and code examples

`base-donnees-publique-medicaments-gouv-fr/search` · data API · France public medicines database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/france-public-medicines-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=base-donnees-publique-medicaments-gouv-fr%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find a French medicine's CIS code ("Ozempic", "pembrolizumab", "which medicines does Novo Nordisk hold in France", "what was authorised in France in 2026"), then call `get` for its packs, prices,…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=base-donnees-publique-medicaments-gouv-fr%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=base-donnees-publique-medicaments-gouv-fr%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "base-donnees-publique-medicaments-gouv-fr/search", "query": "semaglutide"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('base-donnees-publique-medicaments-gouv-fr/search', {'query': 'semaglutide'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("base-donnees-publique-medicaments-gouv-fr/search", {
  "query": "semaglutide"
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
	result, err := c.Run(ctx, "base-donnees-publique-medicaments-gouv-fr/search", sandbase.Params{
		"query": "semaglutide",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/base-donnees-publique-medicaments-gouv-fr/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Results per page.  |
| `query` | string |  | A medicine name or active substance of at least 3 letters (`ozempic`, `sémaglutide`, `pembrolizumab`; accents and case ignored), or an 8-digit CIS code. Text matches the start of a word, then anywhere, in names and…  |
| `holder` | string |  | Marketing authorisation holder or part of it, e.g. `novo nordisk`; accents and case ignored.  |
| `offset` | number |  | `next_offset` from the previous page; repeat the same filters with it.  |
| `authorised_to` | string |  | Latest authorisation date, inclusive: `YYYY`, `YYYY-MM` (the whole month) or `YYYY-MM-DD`. Pattern: ^[0-9]{4}(-[0-9]{2}(-[0-9]{2})?)?$.  |
| `marketed_only` | boolean |  | Only medicines whose marketing status is `Commercialisée`.  |
| `authorised_from` | string |  | Earliest authorisation (AMM) date: `YYYY`, `YYYY-MM` or `YYYY-MM-DD`. Pattern: ^[0-9]{4}(-[0-9]{2}(-[0-9]{2})?)?$.  |

## Details

This API searches the French public medicines database (BDPM) for authorised medicinal products by name, active substance, CIS code, marketing holder, or authorisation date. It returns matched products with their 8-digit CIS code, administration routes, active substances, authorisation status, and marketing status in French and English. It accepts text search queries, date ranges, and filtering flags to narrow results.

### Use cases

- Look up the 8-digit CIS code for a brand-name medicine or active ingredient.
- Identify all medicines authorized in France under a specific marketing authorisation holder.
- Retrieve medicines granted marketing authorisation within a specific year or date range.
- Filter for actively marketed presentations containing a particular pharmaceutical substance.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/base-donnees-publique-medicaments-gouv-fr/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "semaglutide"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `authorised_from` | string | No | Earliest authorisation (AMM) date: `YYYY`, `YYYY-MM` or `YYYY-MM-DD`. Pattern: ^[0-9]{4}(-[0-9]{2}(-[0-9]{2})?)?$. |
| `authorised_to` | string | No | Latest authorisation date, inclusive: `YYYY`, `YYYY-MM` (the whole month) or `YYYY-MM-DD`. Pattern: ^[0-9]{4}(-[0-9]{2}(-[0-9]{2})?)?$. |
| `holder` | string | No | Marketing authorisation holder or part of it, e.g. `novo nordisk`; accents and case ignored. |
| `limit` | number | No | Results per page. |
| `marketed_only` | boolean | No | Only medicines whose marketing status is `Commercialisée`. |
| `offset` | number | No | `next_offset` from the previous page; repeat the same filters with it. |
| `query` | string | No | A medicine name or active substance of at least 3 letters (`ozempic`, `sémaglutide`, `pembrolizumab`; accents and case ignored), or an 8-digit CIS code. Text matches the start of a word, then anywhere, in names and active substances. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "authorised_from": null,
  "authorised_to": null,
  "holder": null,
  "license": {
    "attribution": "Source : base de données publique des médicaments (https://base-donnees-publique.medicaments.gouv.fr), mise à jour du 30/11/2026.",
    "name": "Licence Ouverte / Open Licence 1.0 (Etalab)",
    "url": "https://base-donnees-publique.medicaments.gouv.fr/docs/telechargement/licence_bdpm.pdf"
  },
  "limit": 20,
  "marketed_only": false,
  "next_offset": null,
  "observed_at_ms": 1798478799757,
  "offset": 0,
  "query": "semaglutide",
  "results": [
    {
      "active_substances": [
        "SÉMAGLUTIDE"
      ],
      "authorisation_date": "2018-02-08",
      "authorisation_status": "Autorisation active",
      "authorisation_status_en": "active",
      "cis": "65766192",
      "eu_authorisation_number": "EU/1/17/1251",
      "form": "solution injectable",
      "holders": [
        "NOVO NORDISK (DANEMARK)"
      ],
      "marketing_status": "Commercialisée",
      "marketing_status_en": "marketed",
      "matched_on": "active_substance",
      "name": "OZEMPIC 0,25 mg, solution injectable en stylo prérempli",
      "procedure": "Procédure centralisée",
      "procedure_en": "centralised (EU)",
      "routes": [
        "sous-cutanée"
      ],
      "source_url": "https://base-donnees-publique.medicaments.gouv.fr/medicament/65766192/extrait"
    }
  ],
  "source_files": [
    {
      "name": "CIS_bdpm.txt",
      "updated_at": "2026-11-30",
      "url": "https://base-donnees-publique.medicaments.gouv.fr/download/file/CIS_bdpm.txt"
    }
  ],
  "source_updated_at": "2026-11-30",
  "source_url": "https://base-donnees-publique.medicaments.gouv.fr/telechargement",
  "total_count": 13
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].cis` | The unique 8-digit Code Identifiant de Spécialité (CIS) identifying the medicinal product. |
| `results[].name` | Full brand name of the medicine, including dosage strength and pharmaceutical form. |
| `results[].active_substances[]` | Active chemical substances contained in the medicine, reported in uppercase French. |
| `results[].holders[]` | Entities that hold the marketing authorisation for the product. |
| `results[].authorisation_date` | Date the marketing authorisation (AMM) was granted, formatted as YYYY-MM-DD. |
| `results[].marketing_status_en` | English translation of the commercial status, such as 'marketed'. |
| `results[].procedure_en` | English description of the regulatory authorisation route, such as 'centralised (EU)'. |
| `results[].matched_on` | The field that matched the query parameter, such as 'active_substance'. |
| `total_count` | Total number of matching medicines found across all pages. |
| `next_offset` | Pagination offset integer to pass into subsequent requests, or null when on the last page. |

### Notes

- Text queries require at least 3 characters and ignore letter case and accents; an empty search returns the newest authorisations first.
- Authorisation date parameters accept `YYYY`, `YYYY-MM`, or `YYYY-MM-DD` strings.
- Pass the resulting `cis` code into [base-donnees-publique-medicaments-gouv-fr/get](get.md) for packaging, pricing, and reimbursement rates, or into [base-donnees-publique-medicaments-gouv-fr/assessments](assessments.md) for HAS clinical opinions.
- Data comes from France public medicines database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/base-donnees-publique-medicaments-gouv-fr/search.json`](../../../catalog/models/base-donnees-publique-medicaments-gouv-fr/search.json) · Store page: https://www.sandbase.ai/model/base-donnees-publique-medicaments-gouv-fr/search
