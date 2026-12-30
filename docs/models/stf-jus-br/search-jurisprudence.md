# Brazil Supreme Federal Court Search Jurisprudence API: pricing, parameters and code examples

`stf-jus-br/search-jurisprudence` · data API · Brazil Supreme Federal Court · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/brazil-supreme-federal-court.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=stf-jus-br%2Fsearch-jurisprudence#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Searching Brazilian Supreme Federal Court case law, constitutional rulings, or decisions by keyword, justice (relator), or judgment date range.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=stf-jus-br%2Fsearch-jurisprudence#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=stf-jus-br%2Fsearch-jurisprudence#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "stf-jus-br/search-jurisprudence", "query": "liberdade de expressao"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('stf-jus-br/search-jurisprudence', {'query': 'liberdade de expressao'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("stf-jus-br/search-jurisprudence", {
  "query": "liberdade de expressao"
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
	result, err := c.Run(ctx, "stf-jus-br/search-jurisprudence", sandbase.Params{
		"query": "liberdade de expressao",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/stf-jus-br/search-jurisprudence` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `base` | string |  | Jurisprudence collection to search (default acordaos).  |
| `page` | number |  | 1-based page number (default 1).  |
| `limit` | number |  | Maximum decisions per page (default 10).  |
| `query` | string | yes | Search query in Portuguese (e.g. liberdade de expressao, habeas corpus, ICMS).  |
| `date_to` | string |  | Optional maximum judgment date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `relator` | string |  | Optional reporting justice (Ministro Relator) name filter.  |
| `date_from` | string |  | Optional minimum judgment date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API searches jurisprudence from the Brazil Supreme Federal Court (STF), including acordãos, decisões, súmulas, and informativos. It requires a text query in Portuguese and accepts optional filters for collection type, reporting justice, judgment date range, and pagination parameters.

### Use cases

- Find constitutional precedents related to specific topics like free speech, tax law, or civil rights.
- Track decisions authored by a specific reporting justice (Ministro Relator) over time.
- Monitor newly published rulings within a specific judgment date range.
- Retrieve direct links to the full text (inteiro teor) of STF appellate court rulings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/stf-jus-br/search-jurisprudence" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "liberdade de expressao"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `base` | string | No | Jurisprudence collection to search (default acordaos). |
| `date_from` | string | No | Optional minimum judgment date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `date_to` | string | No | Optional maximum judgment date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Maximum decisions per page (default 10). |
| `page` | number | No | 1-based page number (default 1). |
| `query` | string | Yes | Search query in Portuguese (e.g. liberdade de expressao, habeas corpus, ICMS). |
| `relator` | string | No | Optional reporting justice (Ministro Relator) name filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "base": "acordaos",
      "id": "sjur582143",
      "inteiro_teor_url": "https://portal.stf.jus.br/jurisprudencia/obterInteiroTeor.asp?idDocumento=803807379",
      "julgamento_data": "2026-12-17",
      "orgao_julgador": "Primeira Turma",
      "publicacao_data": "2026-12-18",
      "relator": "FLÁVIO DINO",
      "summary": "Ementa: REFERENDO EM MEDIDA CAUTELAR NA RECLAMAÇÃO CONSTITUCIONAL. AFIRMAÇÃO DE INELEGIBILIDADE DE CANDIDATO. QUESTÃO PREJUDICIAL PENDENTE NO TRIBUNAL SUPERI...",
      "title": "Rcl 95295 Ref",
      "url": "https://jurisprudencia.stf.jus.br/pages/search/sjur582143/false"
    }
  ],
  "page": 1,
  "source_url": "https://jurisprudencia.stf.jus.br/api/search/search",
  "total": 10000
}
```

### Response fields

| Field | Meaning |
|---|---|
| `page` | The current 1-based page number returned in the response. |
| `total` | The total number of jurisprudence records matching the search criteria. |
| `source_url` | The upstream STF API endpoint that provided the data. |
| `items[].id` | Unique STF jurisprudence identifier, such as sjur582143. |
| `items[].base` | The jurisprudence collection the record belongs to, such as acordaos. |
| `items[].title` | The procedural class and case identification number, such as Rcl 95295 Ref. |
| `items[].relator` | Name of the reporting justice (Ministro Relator) who delivered the opinion. |
| `items[].julgamento_data` | Date the ruling was decided, formatted as YYYY-MM-DD. |
| `items[].publicacao_data` | Date the ruling was officially published, formatted as YYYY-MM-DD. |
| `items[].inteiro_teor_url` | Direct URL to download or view the complete judgment document (inteiro teor). |

### Notes

- Date filters `date_from` and `date_to` must adhere to the ISO 8601 format `YYYY-MM-DD`.
- Pagination uses 1-based indexing via `page` and controls page size via `limit` (defaults to 10 items per page).
- To view targeted rulings and statutory summaries, pair this endpoint with [stf-jus-br/get-decision](get-decision.md) or [stf-jus-br/list-sumulas](list-sumulas.md).
- Data comes from Brazil Supreme Federal Court and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/stf-jus-br/search-jurisprudence.json`](../../../catalog/models/stf-jus-br/search-jurisprudence.json) · Store page: https://www.sandbase.ai/model/stf-jus-br/search-jurisprudence
