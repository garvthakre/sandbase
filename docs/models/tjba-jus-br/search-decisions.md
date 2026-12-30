# TJBA Search Decisions API: pricing, parameters and code examples

`tjba-jus-br/search-decisions` · data API · TJBA · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tjba.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tjba-jus-br%2Fsearch-decisions#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding Bahia State Court of Justice precedents, rulings, and case numbers before reading full decision text with get_decision.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tjba-jus-br%2Fsearch-decisions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tjba-jus-br%2Fsearch-decisions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tjba-jus-br/search-decisions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tjba-jus-br/search-decisions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tjba-jus-br/search-decisions", {});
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
	result, err := c.Run(ctx, "tjba-jus-br/search-decisions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tjba-jus-br/search-decisions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1).  |
| `sort` | string |  | Sort order: publication_date (default, newest first) or relevance.  |
| `query` | string |  | Free-text search query across decision text and ementa (assunto).  |
| `date_to` | string |  | Optional publication end date in YYYY-MM-DD format.  |
| `acordaos` | boolean |  | Include collegiate rulings / acordaos (default true).  |
| `per_page` | number |  | Decisions per page (default 10, max 50).  |
| `class_ids` | array |  | Optional procedural class IDs (from list_filters).  |
| `date_from` | string |  | Optional publication start date in YYYY-MM-DD format.  |
| `case_number` | string |  | CNJ case number (formatted or 20 digits) to filter decisions.  |
| `chamber_ids` | array |  | Optional court chamber IDs (from list_filters).  |
| `appeals_panel` | boolean |  | Include appeals panel (Turmas Recursais) decisions (default true).  |
| `rapporteur_ids` | array |  | Optional rapporteur IDs (from list_filters).  |
| `second_instance` | boolean |  | Include 2nd-instance (Segundo Grau) decisions (default true).  |
| `monocratic_decisions` | boolean |  | Include single-judge monocratic decisions (default true).  |

## Details

The TJBA Search Decisions API returns jurisprudence rulings, including monocratic decisions and collegiate acórdãos, from the Bahia State Court of Justice across second-instance and appeals panels. Searches can be executed using keywords, CNJ case numbers, date ranges, or categorical filters such as court chamber and rapporteur IDs. Each result provides summary text, procedural classifications, and a unique decision ID.

### Use cases

- Locate specific precedent decisions and retrieve their IDs before requesting full texts via the get-decision endpoint.
- Monitor recent second-instance criminal or civil rulings issued by a specific rapporteur.
- Track all monocratic and collegiate decisions associated with a 20-digit CNJ case number.
- Filter appellate jurisprudence by publication date range and procedural class to analyze court outcomes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tjba-jus-br/search-decisions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `acordaos` | boolean | No | Include collegiate rulings / acordaos (default true). |
| `appeals_panel` | boolean | No | Include appeals panel (Turmas Recursais) decisions (default true). |
| `case_number` | string | No | CNJ case number (formatted or 20 digits) to filter decisions. |
| `chamber_ids` | array<number> | No | Optional court chamber IDs (from list_filters). |
| `class_ids` | array<number> | No | Optional procedural class IDs (from list_filters). |
| `date_from` | string | No | Optional publication start date in YYYY-MM-DD format. |
| `date_to` | string | No | Optional publication end date in YYYY-MM-DD format. |
| `monocratic_decisions` | boolean | No | Include single-judge monocratic decisions (default true). |
| `page` | number | No | 1-based page number (default 1). |
| `per_page` | number | No | Decisions per page (default 10, max 50). |
| `query` | string | No | Free-text search query across decision text and ementa (assunto). |
| `rapporteur_ids` | array<string> | No | Optional rapporteur IDs (from list_filters). |
| `second_instance` | boolean | No | Include 2nd-instance (Segundo Grau) decisions (default true). |
| `sort` | string | No | Sort order: publication_date (default, newest first) or relevance. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "has_more": true,
  "items": [
    {
      "case_number": "0381118-53.2013.8.05.0001",
      "chamber_id": "21",
      "chamber_name": "PRIMEIRA CAMARA CRIMINAL - PRIMEIRA TURMA",
      "class_id": "417",
      "class_name": "Apelação",
      "class_nature": "Recurso",
      "decision_type": "DECISAO_MONOCRATICA",
      "id": "78d351be-99ff-34e5-b33c-0d971bafba72",
      "instance": "SEGUNDO_GRAU",
      "judgment_date": "2024-10-18T03:00:00Z",
      "published_at": "2026-10-30T03:00:00Z",
      "rapporteur_id": "174",
      "rapporteur_name": "JOSE ALFREDO CERQUEIRA DA SILVA",
      "source": "PJE_MONO",
      "summary": "PODER JUDICIÁRIO TRIBUNAL DE JUSTIÇA DO ESTADO DA BAHIA 2ª Vice Presidência Processo: RECURSO EM SENTIDO ESTRITO n. 0381118-53.2013.8.05.0001 Órgão Julgador:..."
    }
  ],
  "page": 1,
  "per_page": 10,
  "total": 4256894,
  "total_pages": 425690
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].id` | Unique UUID identifier for the decision, used to retrieve full text in downstream endpoints. |
| `items[].case_number` | Standard CNJ format case number associated with the legal proceeding. |
| `items[].chamber_name` | Name of the court chamber or judicial body that processed the case. |
| `items[].class_name` | Procedural classification name of the action, such as Apelação. |
| `items[].decision_type` | Ruling category, such as DECISAO_MONOCRATICA or ACORDAO. |
| `items[].judgment_date` | Date and time the judgment was rendered, formatted as an ISO 8601 UTC timestamp. |
| `items[].published_at` | Date and time the decision was published, formatted as an ISO 8601 UTC timestamp. |
| `items[].rapporteur_name` | Full name of the reporting judge assigned to the case. |
| `items[].summary` | Snippet or initial text extracted from the decision ementa. |
| `has_more` | Boolean flag indicating whether additional pages of results exist beyond the current page. |

### Notes

- Pagination uses 1-based indexing with the `page` parameter, returning up to 50 results per page configured via `per_page` (defaults to 10).
- Filter values for `chamber_ids`, `class_ids`, and `rapporteur_ids` can be discovered using [tjba-jus-br/list-filters](list-filters.md).
- Date filters `date_from` and `date_to` require the `YYYY-MM-DD` string format.
- Retrieve the complete ruling text by passing the `items[].id` to [tjba-jus-br/get-decision](get-decision.md).
- Data comes from TJBA and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tjba-jus-br/search-decisions.json`](../../../catalog/models/tjba-jus-br/search-decisions.json) · Store page: https://www.sandbase.ai/model/tjba-jus-br/search-decisions
