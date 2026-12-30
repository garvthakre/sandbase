# IBGE service data API Noticias API: pricing, parameters and code examples

`servicodados-ibge-gov-br/noticias` · data API · IBGE service data API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ibge-service-data-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=servicodados-ibge-gov-br%2Fnoticias#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Recent IBGE releases (IPCA, PNAD, PIB...), news about a product or matching a keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=servicodados-ibge-gov-br%2Fnoticias#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=servicodados-ibge-gov-br%2Fnoticias#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "servicodados-ibge-gov-br/noticias"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('servicodados-ibge-gov-br/noticias', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("servicodados-ibge-gov-br/noticias", {});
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
	result, err := c.Run(ctx, "servicodados-ibge-gov-br/noticias", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/servicodados-ibge-gov-br/noticias` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `de` | string |  | Published on or after, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `ate` | string |  | Published on or before, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `qtd` | number |  | Items per page (default 10).  |
| `page` | number |  | Page number (1-based); next_page from the previous call.  |
| `tipo` | string |  | Tipo.  |
| `busca` | string |  | Free-text search.  |
| `destaque` | boolean |  | Only highlighted items.  |
| `produto_id` | number |  | Product id from /api/v1/produtos (9173 = PNAD Continua); upstream `idproduto`.  |

## Details

This API returns news articles and official releases published by the IBGE Agência de Notícias feed in reverse chronological order. It accepts optional filter parameters such as free-text search queries, publication date ranges, specific product identifiers, content types, and highlight status. Responses include article titles, summaries, publication timestamps, and pagination metadata.

### Use cases

- Tracking official release statements for key economic indicators like IPCA, PNAD Contínua, and PIB.
- Searching past agency announcements by keyword or publication date range.
- Fetching featured headlines and intro text for external dashboards and news feeds.
- Filtering articles by statistical survey using product identifiers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/servicodados-ibge-gov-br/noticias" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ate` | string | No | Published on or before, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `busca` | string | No | Free-text search. |
| `de` | string | No | Published on or after, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `destaque` | boolean | No | Only highlighted items. |
| `page` | number | No | Page number (1-based); next_page from the previous call. |
| `produto_id` | number | No | Product id from /api/v1/produtos (9173 = PNAD Continua); upstream `idproduto`. |
| `qtd` | number | No | Items per page (default 10). |
| `tipo` | string | No | Tipo. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 6991,
  "items": [
    {
      "data_publicacao": "28/12/2026 09:00:25",
      "destaque": true,
      "editorias": "ibge",
      "id": 49186,
      "imagens": {
        "float_fulltext": "",
        "float_intro": "",
        "image_fulltext": "images/agenciadenoticias/ibge/2026_12/Agenda-IBGE_HOME.jpg",
        "image_fulltext_alt": "",
        "image_fulltext_caption": "",
        "image_intro": "images/agenciadenoticias/ibge/2026_12/Agenda-IBGE_HOME.jpg",
        "image_intro_alt": "",
        "image_intro_caption": ""
      },
      "introducao": "IBGE disponibiliza semanalmente sua agenda. - Foto: Agência IBGE O Instituto Brasileiro de Geografia e Estatística (IBGE) divulgou hoje (28) a Agenda IBGE pa...",
      "link": "http://agenciadenoticias.ibge.gov.br/agencia-noticias/2012-agencia-de-noticias/noticias/49186-ibge-disponibiliza-agenda-semanal-com-programacoes-para-os-dias...",
      "produto_id": 0,
      "produtos": "",
      "produtos_relacionados": "",
      "tipo": "Notícia",
      "titulo": "IBGE disponibiliza Agenda semanal com programações para os dias 28/12 a 3 de janeiro"
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798474971785,
  "page": 1,
  "source_url": "https://servicodados.ibge.gov.br/api/v3/noticias/?qtd=10&page=1",
  "total_pages": 700
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of news items matching the query criteria across all pages. |
| `page` | Current 1-based page number of the returned result set. |
| `next_page` | Page number to fetch in the subsequent request, or null if no further pages exist. |
| `total_pages` | Total number of available pages based on the requested page size. |
| `items[].id` | Unique integer identifier for the article or release. |
| `items[].titulo` | Title or headline of the news article. |
| `items[].introducao` | Opening summary or lead paragraph of the article. |
| `items[].data_publicacao` | Publication timestamp formatted as DD/MM/YYYY HH:mm:ss. |
| `items[].produto_id` | Identifier of the associated IBGE survey or product, or 0 if not linked to a specific product. |
| `items[].link` | Direct URL to the complete article on the IBGE news agency website. |

### Notes

- Date filters (`de` and `ate`) require the format `YYYY-MM-DD`.
- Paginate through results by following `next_page` until it is null, adjusting page size using `qtd` (default is 10).
- Product IDs correspond to surveys found in IBGE product catalogs; for release schedules tied to these surveys, consult [servicodados-ibge-gov-br/calendario](calendario.md).
- Data comes from IBGE service data API and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/servicodados-ibge-gov-br/noticias.json`](../../../catalog/models/servicodados-ibge-gov-br/noticias.json) · Store page: https://www.sandbase.ai/model/servicodados-ibge-gov-br/noticias
