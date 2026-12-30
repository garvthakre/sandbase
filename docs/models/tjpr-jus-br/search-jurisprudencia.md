# TJPR Search Jurisprudencia API: pricing, parameters and code examples

`tjpr-jus-br/search-jurisprudencia` · data API · TJPR · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tjpr.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tjpr-jus-br%2Fsearch-jurisprudencia#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Searching Parana state court (TJPR) case law, ementas, rapporteurs, chambers, and judgment dates by keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tjpr-jus-br%2Fsearch-jurisprudencia#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tjpr-jus-br%2Fsearch-jurisprudencia#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tjpr-jus-br/search-jurisprudencia", "query": "dano moral"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tjpr-jus-br/search-jurisprudencia', {'query': 'dano moral'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tjpr-jus-br/search-jurisprudencia", {
  "query": "dano moral"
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
	result, err := c.Run(ctx, "tjpr-jus-br/search-jurisprudencia", sandbase.Params{
		"query": "dano moral",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tjpr-jus-br/search-jurisprudencia` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number.  |
| `limit` | number |  | Maximum number of decisions to return (1-20).  |
| `query` | string | yes | Free-text search terms (e.g. 'dano moral', 'responsabilidade civil').  |
| `rapporteur` | string |  | Optional rapporteur (Relator) name filter.  |

## Details

The TJPR Search Jurisprudencia API searches case law decisions from the Tribunal de Justiça do Estado do Paraná (TJPR). It accepts a free-text search query with an optional rapporteur filter and pagination settings. The response provides matching decision summaries, case numbers, judicial chambers, judgment dates, and direct document URLs.

### Use cases

- Researching TJPR legal precedents and headnotes (ementas) on specific legal topics.
- Reviewing rulings and case histories associated with a specific reporting judge (Relator).
- Retrieving lawsuit numbers and public TJPR portal links for citation in legal briefs.
- Tracking judicial decisions issued by specific court divisions, such as the Órgão Especial.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tjpr-jus-br/search-jurisprudencia" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "dano moral"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of decisions to return (1-20). |
| `page` | number | No | 1-based page number. |
| `query` | string | Yes | Free-text search terms (e.g. 'dano moral', 'responsabilidade civil'). |
| `rapporteur` | string | No | Optional rapporteur (Relator) name filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "page": 1,
  "query": "dano moral",
  "results": [
    {
      "chamber": "1ª Vice-Presidência",
      "decision_id": "4100000040452832",
      "decision_type": null,
      "ementa": "TRIBUNAL DE JUSTIÇA DO ESTADO DO PARANÁ 1ª VICE-PRESIDÊNCIA Autos nº. 0030625-95.2026.8.16.0030 Recurso: 0030625-95.2026.8.16.0030 ED Classe Processual: Emba...",
      "judgment_date": "27/12/2026",
      "process_number": "0030625-95.2026.8.16.0030",
      "publication_date": null,
      "rapporteur": "Hayton Lee Swain Filho",
      "url": "https://portal.tjpr.jus.br/jurisprudencia/j/4100000040452832/Decisão monocrática-0030625-95.2026.8.16.0030"
    }
  ],
  "total_results": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `page` | Current page number of the search results. |
| `query` | Search terms submitted in the request. |
| `results[]` | List of court decisions matching the search parameters. |
| `results[].chamber` | Judicial chamber or body that rendered the decision. |
| `results[].decision_id` | Unique numeric identifier for the decision record. |
| `results[].ementa` | Text excerpt containing the case summary and legal headnote. |
| `results[].judgment_date` | Date the ruling was rendered, formatted as DD/MM/YYYY. |
| `results[].process_number` | Standard Brazilian CNJ legal lawsuit identifier (NNNNNNN-DD.YYYY.8.16.OOOO). |
| `results[].rapporteur` | Full name of the reporting judge (Relator). |
| `results[].url` | Direct URL to view the decision document on the official TJPR portal. |

### Notes

- Pagination is 1-based via the 'page' parameter, and 'limit' accepts integers from 1 to 20.
- Fields such as 'publication_date', 'decision_type', and 'total_results' may return null depending on document availability.
- To look up decisions directly by case number rather than keyword search, use [tjpr-jus-br/get-process-decisions](get-process-decisions.md).
- Data comes from TJPR and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tjpr-jus-br/search-jurisprudencia.json`](../../../catalog/models/tjpr-jus-br/search-jurisprudencia.json) · Store page: https://www.sandbase.ai/model/tjpr-jus-br/search-jurisprudencia
