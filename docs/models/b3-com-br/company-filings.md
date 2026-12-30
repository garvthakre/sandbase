# B3 listed companies and indices Company Filings API: pricing, parameters and code examples

`b3-com-br/company-filings` · data API · B3 listed companies and indices · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/b3-listed-companies-and-indices.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=b3-com-br%2Fcompany-filings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For a company's regulatory disclosures; filter by `category` id (1 Assembleia, 2 Reunião da Administração, 3 Aviso aos Acionistas, 4 Fato Relevante, 6 Comunicado ao Mercado, 7 Dados Econômico-Financeiros, 8 Valores…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=b3-com-br%2Fcompany-filings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=b3-com-br%2Fcompany-filings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "b3-com-br/company-filings", "code_cvm": "9512"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('b3-com-br/company-filings', {'code_cvm': '9512'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("b3-com-br/company-filings", {
  "code_cvm": "9512"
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
	result, err := c.Run(ctx, "b3-com-br/company-filings", sandbase.Params{
		"code_cvm": "9512",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/b3-com-br/company-filings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number.  |
| `year` | number |  | Calendar year of delivery; defaults to the current year.  |
| `category` | number |  | B3 filing category id; omit for all categories.  |
| `code_cvm` | string | yes | CVM registration code, e.g. `9512`. Pattern: ^[0-9]+$.  |
| `page_size` | number |  | Rows per page; B3 returns an empty page above 120.  |

## Details

This API retrieves paginated regulatory CVM filings delivered by a B3-listed Brazilian company within a specific calendar year. It requires a CVM company registration code and accepts optional filters for filing category, year, and pagination controls.

### Use cases

- Monitor corporate material facts and notices to the market published by a specific issuer.
- Retrieve direct CVM viewer and download links for board meeting minutes and shareholder assembly filings.
- Audit annual regulatory submissions and filing version changes for compliance verification.
- Integrate direct access to Brazilian financial statement disclosure documents into internal research dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/b3-com-br/company-filings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code_cvm": "9512"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | number | No | B3 filing category id; omit for all categories. |
| `code_cvm` | string | Yes | CVM registration code, e.g. `9512`. Pattern: ^[0-9]+$. |
| `page` | number | No | 1-based page number. |
| `page_size` | number | No | Rows per page; B3 returns an empty page above 120. |
| `year` | number | No | Calendar year of delivery; defaults to the current year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": null,
  "code_cvm": "9512",
  "country": "BR",
  "filings": [
    {
      "cancelled_on": null,
      "category": "Comunicado ao Mercado",
      "code_cvm": "9512",
      "company_name": "PETROLEO BRASILEIRO S.A. PETROBRAS",
      "delivered_at": "2026-12-23T18:01:26",
      "delivery": "Apresentação",
      "download_url": "https://www.rad.cvm.gov.br/ENET/frmDownloadDocumento.aspx?Tela=ext&numSequencia=1129140&numVersao=1&numProtocolo=1604434&descTipo=IPE&CodigoInstituicao=1",
      "kind": null,
      "reference_date": "2026-12-23",
      "status": "Ativo",
      "subject": "Petrobras e EDF power solutions firmam parceria para implantação de usina eólica na Bahia com fornecimento de energia renovável à Transpetro",
      "trading_name": "PETROBRAS",
      "type": "Outros Comunicados Não Considerados Fatos Relevantes",
      "version": "1",
      "view_url": "https://www.rad.cvm.gov.br/ENETWEB/frmExibirArquivoIPEExterno.aspx?ID=1604434"
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798474769589,
  "page": 1,
  "page_size": 20,
  "source": "b3.com.br",
  "total_pages": 15,
  "total_records": 284,
  "year": 2026
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code_cvm` | The numeric CVM registration identifier for the queried company as a string. |
| `year` | The calendar year of filing delivery represented in the results. |
| `total_records` | Total count of filings matching the query parameters across all pages. |
| `filings[].category` | The general classification of the filing, such as 'Comunicado ao Mercado'. |
| `filings[].delivered_at` | The timestamp when the filing was submitted to CVM, formatted as an ISO 8601 string. |
| `filings[].subject` | A brief summary or title describing the contents of the regulatory filing. |
| `filings[].status` | The current status of the filing, such as 'Ativo'. |
| `filings[].view_url` | A direct web URL to inspect the filing on the CVM external viewer portal. |
| `filings[].download_url` | A direct web URL to download the raw filing document from CVM. |

### Notes

- If `year` is omitted, the API defaults to the current calendar year.
- The `page_size` parameter cannot exceed 120; passing a higher value results in empty responses.
- Find a company's CVM registration code using [b3-com-br/search-companies](search-companies.md) or [b3-com-br/company](company.md).
- Data comes from B3 listed companies and indices and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/b3-com-br/company-filings.json`](../../../catalog/models/b3-com-br/company-filings.json) · Store page: https://www.sandbase.ai/model/b3-com-br/company-filings
