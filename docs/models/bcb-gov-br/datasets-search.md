# Banco Central do Brasil open data Datasets Search API: pricing, parameters and code examples

`bcb-gov-br/datasets-search` · data API · Banco Central do Brasil open data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/banco-central-do-brasil-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bcb-gov-br%2Fdatasets-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find an SGS series code or an Olinda service name before calling `sgs_series` or `olinda_service`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bcb-gov-br%2Fdatasets-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bcb-gov-br%2Fdatasets-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bcb-gov-br/datasets-search", "q": "codigo_sgs:432"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bcb-gov-br/datasets-search', {'q': 'codigo_sgs:432'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bcb-gov-br/datasets-search", {
  "q": "codigo_sgs:432"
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
	result, err := c.Run(ctx, "bcb-gov-br/datasets-search", sandbase.Params{
		"q": "codigo_sgs:432",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bcb-gov-br/datasets-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string | yes | Free-text query (Solr syntax accepted, e.g. `selic`, `title:IPCA`, `codigo_sgs:433`), or a pasted package_search URL (its `q` is used).  |
| `rows` | number |  | Rows.  |
| `start` | number |  | Offset of the first result; pass `next_start` from the previous page.  |

## Details

Searches the Banco Central do Brasil open data catalogue using free-text queries or Solr search syntax. It returns metadata for matching datasets, including series identifiers, descriptions, periodicities, and direct resource URLs. The endpoint requires a query string and supports optional pagination parameters.

### Use cases

- Look up the SGS series code for macroeconomic indicators like the Selic target rate or IPCA inflation.
- Discover Olinda OData endpoints and Swagger documentation URLs for specific central bank datasets.
- Find datasets matching specific organization units, tags, or update intervals.
- Retrieve dataset identifiers and download URLs before requesting data from [bcb-gov-br/sgs-series](sgs-series.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bcb-gov-br/datasets-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"q": "codigo_sgs:432"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `q` | string | Yes | Free-text query (Solr syntax accepted, e.g. `selic`, `title:IPCA`, `codigo_sgs:433`), or a pasted package_search URL (its `q` is used). |
| `rows` | number | No | Rows. |
| `start` | number | No | Offset of the first result; pass `next_start` from the previous page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "datasets": [
    {
      "codigo_sgs": 432,
      "fim_periodo": null,
      "id": "63be5d3e-6f6e-4194-8a8f-f40638786911",
      "inicio_periodo": "1999-03-05",
      "maintainer": null,
      "metadata_modified": "2026-12-19T00:14:29.434026",
      "name": "432-taxa-de-juros---meta-selic-definida-pelo-copom",
      "notes": "---\r\n```Atenção: Os recursos do tipo WSDL (Interface SOAP do Sistema Gerenciador de Séries Temporais - SGS) serão desativados a partir de 15/01/2027. As solu...",
      "organization": "BCB/Demab",
      "periodicidade": "Diária",
      "resources": [
        {
          "format": "HTML",
          "name": "Informações da série no SGS",
          "url": "https://www3.bcb.gov.br/sgspub/detalhes?ids=432"
        }
      ],
      "tags": [
        "Estatísticas monetárias"
      ],
      "tipo_serie": "Série temporal diária",
      "title": "Taxa de juros - Meta Selic definida pelo Copom",
      "unidade_medida": "Percentual ao ano",
      "url": "https://dadosabertos.bcb.gov.br/dataset/432-taxa-de-juros---meta-selic-definida-pelo-copom"
    }
  ],
  "next_start": null,
  "observed_at_ms": 1798474794613,
  "q": "codigo_sgs:432",
  "rows": 10,
  "start": 0,
  "url": "https://dadosabertos.bcb.gov.br/api/3/action/package_search?q=codigo_sgs:432&rows=10&start=0"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of datasets matching the search query across the catalogue. |
| `datasets[].codigo_sgs` | Numeric identifier for the time series in the Sistema Gerenciador de Séries Temporais (SGS), or null if not an SGS series. |
| `datasets[].id` | Unique UUID assigned to the dataset in the open data portal. |
| `datasets[].periodicidade` | Update frequency of the series, such as 'Diária'. |
| `datasets[].resources[].format` | Data format or interface type for the resource, such as 'HTML', 'API', or 'OData'. |
| `datasets[].resources[].url` | Direct URL to access the dataset resource or documentation. |
| `datasets[].title` | Human-readable title describing the dataset. |
| `datasets[].unidade_medida` | Unit of measurement for the values in the dataset, such as 'Percentual ao ano'. |
| `next_start` | Offset index for fetching the next page of results, or null if there are no further results. |

### Notes

- The query parameter `q` supports plain text keywords as well as Solr syntax such as `codigo_sgs:432` or `title:IPCA`.
- Pagination is controlled via `rows` (maximum 50) and `start`, using `next_start` from previous responses to iterate through results.
- Use discovered `codigo_sgs` identifiers to fetch actual time series data via [bcb-gov-br/sgs-series](sgs-series.md) or Olinda URLs via [bcb-gov-br/olinda-service](olinda-service.md).
- Data comes from Banco Central do Brasil open data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bcb-gov-br/datasets-search.json`](../../../catalog/models/bcb-gov-br/datasets-search.json) · Store page: https://www.sandbase.ai/model/bcb-gov-br/datasets-search
