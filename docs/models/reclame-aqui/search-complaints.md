# Reclame Aqui Complaint Search API: pricing, parameters and code examples

`reclame-aqui/search-complaints` · data API · Reclame Aqui · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/reclame-aqui.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=reclame-aqui%2Fsearch-complaints#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find complaints about a topic ('reembolso', a product name) across Reclame Aqui or within one company.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=reclame-aqui%2Fsearch-complaints#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=reclame-aqui%2Fsearch-complaints#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "reclame-aqui/search-complaints", "query": "magazine luiza"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('reclame-aqui/search-complaints', {'query': 'magazine luiza'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("reclame-aqui/search-complaints", {
  "query": "magazine luiza"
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
	result, err := c.Run(ctx, "reclame-aqui/search-complaints", sandbase.Params{
		"query": "magazine luiza",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/reclame-aqui/search-complaints` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `query` | string | yes | Search term (Portuguese).  |
| `status` | string |  | Restrict to unanswered (PENDING) or answered (ANSWERED) complaints.  |
| `category` | string |  | Category id from facets.categories of a previous search (the site's Categoria filter). Pattern: ^-?[0-9]{1,16}$.  |
| `page_size` | number |  | Page size.  |
| `company_id` | string |  | Restrict to one company (numeric id). Pattern: ^[0-9]{1,12}$.  |
| `problem_type` | string |  | Problem type id from facets.problems of a previous search (the site's Problema filter). Pattern: ^-?[0-9]{1,16}$.  |
| `product_type` | string |  | Product type id from facets.products of a previous search (the site's Produto/Serviço filter), e.g. 0000000000001323 for 'Agência de Comunicação e Marketing'. Pattern: ^-?[0-9]{1,16}$.  |

## Details

This API performs full-text search across public Reclame Aqui complaints, supporting site-wide queries or queries scoped to a specific company ID. It accepts a search term in Portuguese alongside optional filters for complaint status, category, product type, and problem type. Responses return matching complaints, facet counts for categories and products, and aggregated statistics for the top companies matching the query.

### Use cases

- Find consumer complaints referencing specific keywords, such as refund issues or defective items, across the entire platform.
- Track brand mentions or customer grievances regarding a competitor within their complaints history.
- Drill down into a company's specific product line or issue types using faceted category and problem IDs.
- Identify unanswered consumer complaints to monitor ongoing customer service friction.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/reclame-aqui/search-complaints" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "magazine luiza"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Category id from facets.categories of a previous search (the site's Categoria filter). Pattern: ^-?[0-9]{1,16}$. |
| `company_id` | string | No | Restrict to one company (numeric id). Pattern: ^[0-9]{1,12}$. |
| `page` | number | No | Page. |
| `page_size` | number | No | Page size. |
| `problem_type` | string | No | Problem type id from facets.problems of a previous search (the site's Problema filter). Pattern: ^-?[0-9]{1,16}$. |
| `product_type` | string | No | Product type id from facets.products of a previous search (the site's Produto/Serviço filter), e.g. 0000000000001323 for 'Agência de Comunicação e Marketing'. Pattern: ^-?[0-9]{1,16}$. |
| `query` | string | Yes | Search term (Portuguese). |
| `status` | string | No | Restrict to unanswered (PENDING) or answered (ANSWERED) complaints. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "companies": [
    {
      "id": "29266",
      "matching_complaints": 380200,
      "name": "Magazine Luiza - Loja Online",
      "reputation": "GREAT",
      "score": 8.2,
      "shortname": "magazine-luiza-loja-online",
      "solved_rate": 89.7,
      "verified": false
    }
  ],
  "company_id": null,
  "complaints": [
    {
      "category_id": null,
      "company_id": "425",
      "company_name": "Brastemp",
      "company_shortname": "brastemp-consul",
      "created": "2026-12-13T10:20:42",
      "deal_again": null,
      "description": "FIZ UMA COMPRA DIRETAMENTE COM VENDEDOR BRASTEMP PELO MARKTPLACE MAGAZINE LUIZA, FIZ A COMPRA NO DIA 18/11/2026 COM PREVISÃO DE ENTEGA NO DIA 17-22/12. JÁ EN...",
      "evaluated": false,
      "id": "GVbMiOzHNggxeJYi",
      "interaction_count": 0,
      "legacy_id": 267185299,
      "modified": "2026-12-13T10:20:54",
      "problem_type_id": null,
      "product_type_id": null,
      "score": null,
      "solved": false,
      "status": "PENDING",
      "title": "FIZ UMA COMPRA, ESTOU PAGANDO E ATÉ AGORA O PEDIDO NÃO FOI SE QUER FATURADO.",
      "url": "https://www.reclameaqui.com.br/brastemp-consul/fiz-uma-compra-estou-pagando-e-ate-agora-o-pedido-nao-foi-se-quer-faturado_GVbMiOzHNggxeJYi/",
      "user_city": "Jaboatão dos Guararapes",
      "user_state": "PE"
    }
  ],
  "count": 10,
  "country": "BR",
  "facets": {
    "categories": [
      {
        "count": 82903,
        "id": "0000000000000060",
        "name": "Eletrodomésticos"
      }
    ],
    "problems": [
      {
        "count": 111028,
        "id": "0000000000000001",
        "name": "Atraso na entrega"
      }
    ],
    "products": [
      {
        "count": 53097,
        "id": "0000000000000000",
        "name": "Outro Tipo de produto/Serviço"
      }
    ]
  },
  "language": "pt-BR",
  "next_page": 2,
  "observed_at_ms": 1797168194729,
  "page": 1,
  "page_size": 10,
  "query": "magazine luiza",
  "status": null,
  "total": 682973
}
```

### Response fields

| Field | Meaning |
|---|---|
| `companies[].id` | The unique numeric ID string identifying a company associated with the search matches. |
| `companies[].reputation` | The overall reputation tier of the matched company, such as 'GREAT' or 'RA1000'. |
| `companies[].solved_rate` | The percentage of complaints resolved by the company, represented as a floating-point number out of 100. |
| `complaints[].id` | The alphanumeric identifier for the individual complaint. |
| `complaints[].status` | The processing status of the complaint, indicating whether it is pending an answer ('PENDING') or resolved. |
| `complaints[].created` | The ISO 8601 timestamp indicating when the complaint was submitted. |
| `complaints[].user_city` | The city of the user who filed the complaint. |
| `facets.problems[].id` | The zero-padded numeric string ID representing a problem type facet to use in refined queries. |
| `total` | The total count of complaints across the platform matching the search query. |

### Notes

- The search query performs word-level matching; multi-word inputs match any included word, so narrowing results requires using the returned `facets` IDs in subsequent requests with `category`, `product_type`, or `problem_type`.
- Pagination is managed via `page` and `page_size`, with the next target page indicated by `next_page` in the response.
- To inspect a company's complaints without executing a keyword search, use [reclame-aqui/company-complaints](company-complaints.md).
- Zero matching records is a valid response condition returning an empty list for `complaints` with a `total` of 0.
- Data comes from Reclame Aqui and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/reclame-aqui/search-complaints.json`](../../../catalog/models/reclame-aqui/search-complaints.json) · Store page: https://www.sandbase.ai/model/reclame-aqui/search-complaints
