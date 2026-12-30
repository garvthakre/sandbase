# B3 listed companies and indices Company API: pricing, parameters and code examples

`b3-com-br/company` · data API · B3 listed companies and indices · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/b3-listed-companies-and-indices.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=b3-com-br%2Fcompany#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After `search_companies` returned a `code_cvm`, or when the CVM code is known.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=b3-com-br%2Fcompany#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=b3-com-br%2Fcompany#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "b3-com-br/company", "code_cvm": "9512"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('b3-com-br/company', {'code_cvm': '9512'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("b3-com-br/company", {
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
	result, err := c.Run(ctx, "b3-com-br/company", sandbase.Params{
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

Same call via the path form: `POST /v1/api/b3-com-br/company` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `code_cvm` | string | yes | CVM registration code, e.g. `9512` (Petrobras). Pattern: ^[0-9]+$.  |
| `include_financials` | boolean |  | Also fetch the economic-financial summary (one more request).  |

## Details

This API returns detailed profile information for a company listed on the B3 Brazilian exchange, including official names, tax ID (CNPJ), industry classification, and registered trading tickers with their corresponding ISINs. It requires a CVM registration code and optionally accepts a flag to include economic-financial summaries.

### Use cases

- Map a company's CVM code to its primary B3 trading ticker and international securities identifiers (ISINs).
- Retrieve corporate profile data such as corporate name, CNPJ, and business activity description for regulatory verification.
- Determine a company's B3 market governance segment and industry classification levels (sector, subsector, and segment).
- Identify the designated share bookkeeper banks for common and preferred stock classes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/b3-com-br/company" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code_cvm": "9512"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code_cvm` | string | Yes | CVM registration code, e.g. `9512` (Petrobras). Pattern: ^[0-9]+$. |
| `include_financials` | boolean | No | Also fetch the economic-financial summary (one more request). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "activity": "Pesquisa. lavra. refinação. processamento. comércio e transporte de petróleo. de seus derivados. de gás natural e de outros hidrocarbonetos fluidos. além das...",
  "bdr_type": null,
  "bookkeeper_common": "BRADESCO",
  "bookkeeper_preferred": "BRADESCO",
  "cnpj": "33000167000101",
  "code_cvm": "9512",
  "codes": [
    {
      "code": "PETR3",
      "isin": "BRPETRACNOR9"
    }
  ],
  "company_name": "PETROLEO BRASILEIRO S.A. PETROBRAS",
  "country": "BR",
  "financials": null,
  "has_bdr": false,
  "has_emissions": false,
  "has_quotation": true,
  "industry_classification": {
    "sector": "Petróleo. Gás e Biocombustíveis",
    "segment": "Exploração. Refino e Distribuição",
    "subsector": "Petróleo. Gás e Biocombustíveis",
    "text": "Petróleo. Gás e Biocombustíveis / Petróleo. Gás e Biocombustíveis / Exploração. Refino e Distribuição"
  },
  "industry_classification_en": null,
  "issuing_company": "PETR",
  "last_update": "2026-12-23T23:44:19",
  "main_code": "PETR4",
  "market": "BOVESPA NIVEL 2",
  "market_indicator": "17",
  "observed_at_ms": 1798474757551,
  "quoted_since": "1977-07-20",
  "source": "b3.com.br",
  "status": "A",
  "trading_name": "PETROBRAS",
  "url": "https://sistemaswebb3-listados.b3.com.br/listedCompaniesPage/main/9512/PETR/overview?language=pt-br",
  "website": "www.petrobras.com.br"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code_cvm` | The company's numeric registration code with the Brazilian Securities and Exchange Commission (CVM). |
| `cnpj` | The company's 14-digit Brazilian corporate tax identification number without punctuation. |
| `company_name` | The full legal entity name registered with regulatory authorities. |
| `trading_name` | The abbreviated or commercial name used for trading display on B3. |
| `main_code` | The primary stock ticker symbol used for trading on the exchange. |
| `codes[].code` | An individual security ticker symbol, such as an equity share or debenture. |
| `codes[].isin` | The 12-character International Securities Identification Number corresponding to the ticker. |
| `market` | The B3 market listing segment or corporate governance tier (for example, BOVESPA NIVEL 2). |
| `industry_classification.sector` | The top-level economic sector category defined by B3. |
| `quoted_since` | The date the company's securities were first quoted on the exchange, formatted as YYYY-MM-DD. |

### Notes

- The `code_cvm` parameter must consist only of digits, which can be retrieved first using [b3-com-br/search-companies](search-companies.md).
- Setting `include_financials` to `true` populates the `financials` object with economic and financial summaries, which defaults to `null`.
- Trading tickers and ISINs are returned in the `codes` array, while `main_code` indicates the primary listing ticker.
- Data comes from B3 listed companies and indices and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/b3-com-br/company.json`](../../../catalog/models/b3-com-br/company.json) · Store page: https://www.sandbase.ai/model/b3-com-br/company
