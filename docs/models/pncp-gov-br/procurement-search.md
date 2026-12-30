# PNCP Brazil Procurement Search API: pricing, parameters and code examples

`pncp-gov-br/procurement-search` · data API · PNCP Brazil · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pncp-brazil.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pncp-gov-br%2Fprocurement-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Brazilian tender, contract, and minute summaries from the PNCP portal using keyword queries, document type, state code, modality, and status.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pncp-gov-br%2Fprocurement-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pncp-gov-br%2Fprocurement-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pncp-gov-br/procurement-search", "query": "notebook"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pncp-gov-br/procurement-search', {'query': 'notebook'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pncp-gov-br/procurement-search", {
  "query": "notebook"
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
	result, err := c.Run(ctx, "pncp-gov-br/procurement-search", sandbase.Params{
		"query": "notebook",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pncp-gov-br/procurement-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `sort` | string |  | Sort.  |
| `query` | string | yes | Keywords matched against the notice object and description, e.g. 'merenda escolar' or 'notebook'.  |
| `state` | string |  | Two-letter UF code of the buyer, e.g. SP, RJ, MG. Pattern: ^[A-Za-z]{2}$.  |
| `status` | string |  | Notice phase filter (editais only), as on the PNCP portal: receiving_proposals = open for bids, under_evaluation = bidding closed and under judgment, closed = concluded (encerradas), all = no filter.  |
| `modality` | number |  | PNCP modality code: 1 Leilão eletrônico, 2 Diálogo competitivo, 3 Concurso, 4 Concorrência eletrônica, 5 Concorrência presencial, 6 Pregão eletrônico, 7 Pregão presencial, 8 Dispensa, 9 Inexigibilidade, 10 Manifestação…  |
| `page_size` | number |  | Page size.  |
| `document_type` | string |  | edital = tender notice, ata = price-registration minutes, contrato = signed contract.  |
| `government_level` | string |  | Government level.  |

## Details

This API searches Brazil's national public procurement portal (PNCP) across federal, state, and municipal buyers. It returns paginated summary records of tender notices (edital), price-registration minutes (ata), or contracts (contrato) matching a search query. Requests accept a keyword query alongside optional filters for document type, location, government level, procurement modality, and status.

### Use cases

- Find open tender notices for specific hardware, goods, or services across Brazilian municipalities.
- Track state-level procurement publications filtered by two-letter state codes (UF).
- Monitor contracts and price-registration minutes for a specific category or keyword.
- Retrieve the PNCP control number required to query complete tender details.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pncp-gov-br/procurement-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "notebook"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `document_type` | string | No | edital = tender notice, ata = price-registration minutes, contrato = signed contract. |
| `government_level` | string | No | Government level. |
| `modality` | number | No | PNCP modality code: 1 Leilão eletrônico, 2 Diálogo competitivo, 3 Concurso, 4 Concorrência eletrônica, 5 Concorrência presencial, 6 Pregão eletrônico, 7 Pregão presencial, 8 Dispensa, 9 Inexigibilidade, 10 Manifestação de interesse, 11 Pré-qualificação, 12 Credenciamento, 13 Leilão presencial, 14 Inaplicabilidade. |
| `page` | number | No | Page. |
| `page_size` | number | No | Page size. |
| `query` | string | Yes | Keywords matched against the notice object and description, e.g. 'merenda escolar' or 'notebook'. |
| `sort` | string | No | Sort. |
| `state` | string | No | Two-letter UF code of the buyer, e.g. SP, RJ, MG. Pattern: ^[A-Za-z]{2}$. |
| `status` | string | No | Notice phase filter (editais only), as on the PNCP portal: receiving_proposals = open for bids, under_evaluation = bidding closed and under judgment, closed = concluded (encerradas), all = no filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "next_page": 2,
  "observed_at_ms": 1798436906235,
  "page": 1,
  "page_size": 20,
  "query": {
    "document_type": "edital",
    "government_level": null,
    "modality": null,
    "query": "notebook",
    "sort": "newest",
    "state": null,
    "status": "all"
  },
  "records": [
    {
      "branch": "Não se aplica",
      "buyer_cnpj": "08740466000135",
      "buyer_name": "MUNICIPIO DE PEDRA LAVRADA",
      "cancelled": false,
      "city": "Pedra Lavrada",
      "description": "[Portal de Compras Públicas] - AQUISIÇÃO DE KITS ESCOLARES PARA ATENDER AS NECESSIDADES DA SECRETARIA DE EDUCAÇÃO DESTA PREFEITURA MUNICIPAL DE PEDRA LAVRADA",
      "document_type": "edital",
      "document_type_label": "Edital",
      "government_level": "Municipal",
      "government_level_code": "M",
      "has_result": false,
      "id": "353499645ee817376d191d8319cd056c",
      "modality": "Pregão - Eletrônico",
      "modality_code": 6,
      "number": "0022",
      "pncp_control_number": "08740466000135-1-000030/2026",
      "procurement_control_number": "08740466000135-1-000030/2026",
      "proposals_close_at": "2026-12-23T08:30",
      "proposals_open_at": "2026-12-11T18:30",
      "published_at": "2026-12-11T18:11:45.420716",
      "sequence": 30,
      "signed_at": null,
      "source_url": "https://pncp.gov.br/app/editais/08740466000135/2026/30",
      "state": "PB",
      "status": "Divulgada no PNCP",
      "status_code": "1",
      "title": "Edital nº 0022/2026",
      "total_value_brl": null,
      "unit_code": "1",
      "unit_name": "Prefeitura Municipal de Pedra Lavrada",
      "updated_at": "2026-12-24T13:23:23.180381079",
      "year": 2026
    }
  ],
  "source_url": "https://www.pncp.gov.br/api/search/?q=notebook&tipos_documento=edital&ordenacao=-data&pagina=1&tam_pagina=20",
  "total": 37936
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of procurement records matching the search query and filters. |
| `next_page` | The page number for the next set of results, or null if on the last page. |
| `records[].pncp_control_number` | Unique PNCP identifier for the procurement process, formatted as buyer CNPJ, unit code, sequence, and year. |
| `records[].buyer_cnpj` | 14-digit Brazilian taxpayer identification number (CNPJ) of the purchasing public entity. |
| `records[].buyer_name` | Official legal name of the public organization conducting the procurement. |
| `records[].modality` | Legal procurement format used, such as Pregão - Eletrônico or Concorrência. |
| `records[].state` | Two-letter state abbreviation (UF) where the purchasing entity is located. |
| `records[].proposals_close_at` | ISO datetime deadline for submitting bids or proposals. |
| `records[].source_url` | Direct URL to view the procurement documentation on the public PNCP website. |

### Notes

- Pass `records[].pncp_control_number` to pncp-gov-br/procurement-detail to retrieve the full notice, items, and attached documents.
- State filters must use standard two-letter Brazilian UF codes (e.g., 'SP', 'RJ', 'MG').
- Results paginate via the `page` and `page_size` parameters, with `next_page` showing the subsequent index.
- Data comes from PNCP Brazil and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pncp-gov-br/procurement-search.json`](../../../catalog/models/pncp-gov-br/procurement-search.json) · Store page: https://www.sandbase.ai/model/pncp-gov-br/procurement-search
