# TJSP e-SAJ case records Get Case API: pricing, parameters and code examples

`esaj-tjsp-jus-br/get-case` · data API · TJSP e-SAJ case records · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tjsp-e-saj-case-records.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=esaj-tjsp-jus-br%2Fget-case#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_cases, or when you already have a CNJ number or a show.do URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=esaj-tjsp-jus-br%2Fget-case#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=esaj-tjsp-jus-br%2Fget-case#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "esaj-tjsp-jus-br/get-case", "case_number": "1109832-78.2026.8.26.0053"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('esaj-tjsp-jus-br/get-case', {'case_number': '1109832-78.2026.8.26.0053'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("esaj-tjsp-jus-br/get-case", {
  "case_number": "1109832-78.2026.8.26.0053"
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
	result, err := c.Run(ctx, "esaj-tjsp-jus-br/get-case", sandbase.Params{
		"case_number": "1109832-78.2026.8.26.0053",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/esaj-tjsp-jus-br/get-case` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted https://esaj.tjsp.jus.br/cpopg/show.do?processo.codigo=... or /cposg/show.do?... URL.  |
| `foro` | number |  | processo.foro for a first-instance codigo (from search_cases foro_code). Optional: show.do answers without it.  |
| `codigo` | string |  | processo.codigo from search_cases (13 characters). Pattern: ^[A-Za-z0-9]{13}$.  |
| `instance` | string |  | Which instance's record to read. Overridden by the application in url when url is given.  |
| `case_number` | string |  | CNJ number NNNNNNN-DD.AAAA.8.26.OOOO (punctuation optional). On the second instance a number that matches several appeals fails with invalid_input listing their codes.  |

## Details

This API retrieves a public court case record from the Tribunal de Justiça de São Paulo (TJSP) e-SAJ portal. It returns metadata such as court assignment, judge, claim value, subjects, involved parties, legal representatives, and listed petitions. A case can be queried by its CNJ case number, internal e-SAJ codigo, or direct show.do page URL.

### Use cases

- Look up case parties, judges, and claim amounts using an identified CNJ number.
- Retrieve complete case details following up on results from search queries.
- Audit active legal representatives and opposing counsel assigned to a lawsuit.
- Extract filed petitions, related cases, and hearing schedules for a specific proceeding.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/esaj-tjsp-jus-br/get-case" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"case_number": "1109832-78.2026.8.26.0053"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `case_number` | string | No | CNJ number NNNNNNN-DD.AAAA.8.26.OOOO (punctuation optional). On the second instance a number that matches several appeals fails with invalid_input listing their codes. |
| `codigo` | string | No | processo.codigo from search_cases (13 characters). Pattern: ^[A-Za-z0-9]{13}$. |
| `foro` | number | No | processo.foro for a first-instance codigo (from search_cases foro_code). Optional: show.do answers without it. |
| `instance` | string | No | Which instance's record to read. Overridden by the application in url when url is given. |
| `url` | string | No | A pasted https://esaj.tjsp.jus.br/cpopg/show.do?processo.codigo=... or /cposg/show.do?... URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "area": "Cível",
  "case_number": "1109832-78.2026.8.26.0053",
  "claim_value": "R$ 3.793.300,14",
  "class": "Procedimento Comum Cível",
  "codigo": "1H0010UBT0000",
  "control_number": "2026/001392",
  "court": "1ª Vara de Fazenda Pública",
  "distributed_at": "2026-07-20",
  "distribution": "20/07/2026 às 12:14 - Livre",
  "first_instance_cases": [],
  "foro": "Foro Central - Fazenda Pública/Acidentes",
  "foro_code": 53,
  "hearings": [],
  "incidents": [],
  "instance": "first",
  "judge": "Tainá Passamani Correa",
  "judging_body": null,
  "judgments": [],
  "observed_at_ms": 1798476620900,
  "origin": null,
  "other_subjects": "Contratos Administrativos",
  "parties": [
    {
      "name": "Softplan Planejamento e Sistemas Ltda",
      "representatives": [
        {
          "name": "Rafael de Alencar Araripe Carneiro",
          "role": "Advogado"
        }
      ],
      "role": "Reqte"
    }
  ],
  "petitions": [
    {
      "date": "2026-07-21",
      "type": "Emenda à Inicial"
    }
  ],
  "rapporteur": null,
  "related_cases": [],
  "section": null,
  "subject": "Nulidade / Anulação",
  "url": "https://esaj.tjsp.jus.br/cpopg/show.do?processo.codigo=1H0010UBT0000&processo.foro=53",
  "volume": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `case_number` | The standard CNJ case identifier formatted as NNNNNNN-DD.AAAA.8.26.OOOO. |
| `claim_value` | The declared monetary value of the claim in Brazilian Real, formatted as a currency string. |
| `court` | The judicial branch or court unit handling the proceeding. |
| `judge` | The name of the presiding judge assigned to the case. |
| `parties[].name` | The full legal name of an involved party. |
| `parties[].role` | The procedural role of the party in the lawsuit, such as Reqte or Reqda. |
| `parties[].representatives[].name` | The name of the legal representative or attorney representing the party. |
| `petitions[].date` | The submission date of the petition formatted as YYYY-MM-DD. |
| `petitions[].type` | The descriptive classification or title of the filed petition. |
| `url` | The canonical source URL of the case record on the e-SAJ portal. |

### Notes

- Cases can be identified using `case_number`, `codigo` (plus `foro` for first instance), or a direct `url`; cases that do not exist return `not_found`, while sealed cases return `upstream_blocked`.
- Docket movements are not included in this response; fetch them via [esaj-tjsp-jus-br/get-case-movements](get-case-movements.md).
- Use esaj-tjsp-jus-br/search-cases to locate `case_number` or `codigo` values before retrieving detailed records.
- In second-instance queries, if a single CNJ number maps to multiple appeals, the request returns an `invalid_input` error listing the matching codes.
- Data comes from TJSP e-SAJ case records and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/esaj-tjsp-jus-br/get-case.json`](../../../catalog/models/esaj-tjsp-jus-br/get-case.json) · Store page: https://www.sandbase.ai/model/esaj-tjsp-jus-br/get-case
