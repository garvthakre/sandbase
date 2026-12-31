# TJBA Decision Details API: pricing, parameters and code examples

`tjba-jus-br/get-decision` · data API · TJBA · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tjba.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tjba-jus-br%2Fget-decision#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading the complete text of a specific Bahia State Court of Justice ruling once you have its CNJ case number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tjba-jus-br%2Fget-decision#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tjba-jus-br%2Fget-decision#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tjba-jus-br/get-decision", "case_number": "0381118-53.2013.8.05.0001"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tjba-jus-br/get-decision', {'case_number': '0381118-53.2013.8.05.0001'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tjba-jus-br/get-decision", {
  "case_number": "0381118-53.2013.8.05.0001"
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
	result, err := c.Run(ctx, "tjba-jus-br/get-decision", sandbase.Params{
		"case_number": "0381118-53.2013.8.05.0001",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tjba-jus-br/get-decision` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `case_number` | string | yes | CNJ case number (formatted e.g. 8001140-90.2025.8.05.0114 or 20 digits).  |
| `decision_id` | string |  | Optional decision UUID when a case has multiple published rulings.  |

## Details

This API retrieves detailed metadata, summary text, and ruling details for a specific Bahia State Court of Justice (TJBA) jurisprudence decision. It requires a CNJ case number and optionally accepts a specific decision UUID when a case has multiple rulings.

### Use cases

- Fetching the full judicial summary and metadata for a known TJBA case number.
- Targeting and inspecting a specific ruling UUID found through search results.
- Verifying the judging panel, rapporteur, and judgment date of an appellate decision.
- Tracking whether a ruling is an individual monocratic decision or an en banc decision.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tjba-jus-br/get-decision" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"case_number": "0381118-53.2013.8.05.0001", "decision_id": "78d351be-99ff-34e5-b33c-0d971bafba72"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `case_number` | string | Yes | CNJ case number (formatted e.g. 8001140-90.2025.8.05.0114 or 20 digits). |
| `decision_id` | string | No | Optional decision UUID when a case has multiple published rulings. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "case_number": "0381118-53.2013.8.05.0001",
  "chamber_id": "21",
  "chamber_name": "PRIMEIRA CAMARA CRIMINAL - PRIMEIRA TURMA",
  "class_id": "417",
  "class_name": "Apelação",
  "class_nature": "Recurso",
  "content_type": "text/html",
  "decision_count": 13,
  "decision_type": "DECISAO_MONOCRATICA",
  "full_text": null,
  "id": "78d351be-99ff-34e5-b33c-0d971bafba72",
  "instance": "SEGUNDO_GRAU",
  "judgment_date": "2024-10-18T03:00:00Z",
  "published_at": "2026-10-30T03:00:00Z",
  "rapporteur_id": "174",
  "rapporteur_name": "JOSE ALFREDO CERQUEIRA DA SILVA",
  "source": "PJE_MONO",
  "summary": "PODER JUDICIÁRIO TRIBUNAL DE JUSTIÇA DO ESTADO DA BAHIA 2ª Vice Presidência Processo: RECURSO EM SENTIDO ESTRITO n. 0381118-53.2013.8.05.0001 Órgão Julgador:..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `case_number` | The standard CNJ case identifier as a formatted string. |
| `id` | The unique UUID identifying the specific judicial decision. |
| `chamber_name` | The judicial chamber or panel that issued the decision. |
| `class_name` | The procedural legal class of the proceeding, such as Apelação. |
| `decision_type` | The classification of the ruling, such as DECISAO_MONOCRATICA. |
| `judgment_date` | The date and time the decision was rendered, formatted as an ISO 8601 UTC string. |
| `rapporteur_name` | The full name of the reporting judge assigned to the case. |
| `decision_count` | The total number of published decisions associated with this case number. |
| `summary` | The legal headnote or summary text (ementa) of the decision. |

### Notes

- The `case_number` can be submitted as a formatted CNJ string (e.g., `0381118-53.2013.8.05.0001`) or as 20 contiguous digits.
- If a case has multiple published decisions (indicated by `decision_count`), supply `decision_id` to retrieve a specific ruling.
- To discover case numbers and ruling UUIDs before fetching full details, use [tjba-jus-br/search-decisions](search-decisions.md).
- Data comes from TJBA and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tjba-jus-br/get-decision.json`](../../../catalog/models/tjba-jus-br/get-decision.json) · Store page: https://www.sandbase.ai/model/tjba-jus-br/get-decision
