# TJPR Get Process Decisions API: pricing, parameters and code examples

`tjpr-jus-br/get-process-decisions` · data API · TJPR · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tjpr.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tjpr-jus-br%2Fget-process-decisions#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Looking up published TJPR acordaos and decisions for a known Parana court case number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tjpr-jus-br%2Fget-process-decisions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tjpr-jus-br%2Fget-process-decisions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tjpr-jus-br/get-process-decisions", "process_number": "0000154-12.2025.8.16.0037"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tjpr-jus-br/get-process-decisions', {'process_number': '0000154-12.2025.8.16.0037'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tjpr-jus-br/get-process-decisions", {
  "process_number": "0000154-12.2025.8.16.0037"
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
	result, err := c.Run(ctx, "tjpr-jus-br/get-process-decisions", sandbase.Params{
		"process_number": "0000154-12.2025.8.16.0037",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tjpr-jus-br/get-process-decisions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of decisions to return.  |
| `process_number` | string | yes | CNJ process number (e.g. '0000154-12.2025.8.16.0037').  |

## Details

This API retrieves published court decisions and appellate rulings (acórdãos) from the Tribunal de Justiça do Paraná (TJPR) for a specific lawsuit. It accepts a standard CNJ case process number and an optional result limit. The response details each ruling's chamber, rapporteur, headnote (ementa), judgment date, and official portal URL.

### Use cases

- Tracking appellate rulings and acórdãos issued for a known TJPR lawsuit.
- Extracting official decision summaries (ementas) to analyze case outcomes.
- Auditing assigned court chambers and reporting judges for specific court proceedings.
- Retrieving direct links to full decision texts hosted on the TJPR portal.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tjpr-jus-br/get-process-decisions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"process_number": "0000154-12.2025.8.16.0037"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of decisions to return. |
| `process_number` | string | Yes | CNJ process number (e.g. '0000154-12.2025.8.16.0037'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "process_number": "0000154-12.2025.8.16.0037",
  "results": [
    {
      "chamber": "15ª Câmara Cível",
      "decision_id": "4100000040909641",
      "decision_type": "Acórdão",
      "ementa": "APELAÇÃO CÍVEL. AÇÃO DE REPARAÇÃO DE DANOS MORAIS C/C REPETIÇÃO DO INDÉBITO. EMPRÉSTIMO BANCÁRIO. CONTRATAÇÃO ELETRÔNICA MEDIANTE BIOMETRIA FACIAL. REFINANCI...",
      "judgment_date": "12/12/2026",
      "process_number": "0000154-12.2025.8.16.0037",
      "publication_date": null,
      "rapporteur": "Jucimar Novochadlo",
      "url": "https://portal.tjpr.jus.br/jurisprudencia/j/4100000040909641/Acórdão-0000154-12.2025.8.16.0037"
    }
  ],
  "total_results": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `process_number` | The CNJ process number queried in the request. |
| `results[].chamber` | The judicial body or panel that ruled on the case, such as a specific civil chamber. |
| `results[].decision_id` | The unique numeric identifier for the decision within the TJPR system. |
| `results[].decision_type` | The category of the judicial decision, such as Acórdão. |
| `results[].ementa` | The headnote or syllabus summarizing the decision's legal points and factual background. |
| `results[].judgment_date` | The date when the judgment was delivered, formatted as DD/MM/YYYY. |
| `results[].publication_date` | The official publication date of the ruling, or null if unavailable. |
| `results[].rapporteur` | The full name of the reporting judge (relator) responsible for the decision. |
| `results[].url` | The direct web link to the official decision document on the TJPR portal. |
| `total_results` | The total count of matching decisions available for the case, or null if not populated. |

### Notes

- Process numbers must follow standard CNJ formatting including dots and hyphens (e.g., '0000154-12.2025.8.16.0037').
- Use the 'limit' parameter to cap the number of returned decision items.
- To query TJPR jurisprudence by text search or subject matter instead of a single process number, use [tjpr-jus-br/search-jurisprudencia](search-jurisprudencia.md).
- Data comes from TJPR and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tjpr-jus-br/get-process-decisions.json`](../../../catalog/models/tjpr-jus-br/get-process-decisions.json) · Store page: https://www.sandbase.ai/model/tjpr-jus-br/get-process-decisions
