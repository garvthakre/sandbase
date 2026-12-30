# B3 listed companies and indices Search Companies API: pricing, parameters and code examples

`b3-com-br/search-companies` · data API · B3 listed companies and indices · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/b3-listed-companies-and-indices.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=b3-com-br%2Fsearch-companies#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

First step to find a company's CVM code (`code_cvm`), issuer code and trading name for the detail functions.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=b3-com-br%2Fsearch-companies#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=b3-com-br%2Fsearch-companies#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "b3-com-br/search-companies"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('b3-com-br/search-companies', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("b3-com-br/search-companies", {});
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
	result, err := c.Run(ctx, "b3-com-br/search-companies", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/b3-com-br/search-companies` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number.  |
| `query` | string |  | Company name or ticker prefix (e.g. `petro`, `PETR`). Omit to enumerate the registry.  |
| `page_size` | number |  | Rows per page; B3 returns an empty page above 120.  |
| `listing_year` | number |  | List companies that listed in this year instead of searching; cannot be combined with `query`.  |

## Details

This endpoint searches B3's official registry of listed companies or enumerates all entries page by page. It accepts an optional search query for company names or ticker prefixes, or a specific listing year to filter companies that debuted in that year. The response returns company profiles including their regulatory CVM code, issuing company symbol, CNPJ, and market classification.

### Use cases

- Look up a company's CVM code (`code_cvm`) or issuing code by name to query detailed corporate endpoints.
- Resolve ticker prefixes like 'PETR' or 'VALE' to their registered legal names and CNPJ numbers.
- List all corporate entities and financial vehicles that officially debuted on B3 in a specific year.
- Enumerate the entire registry of B3-listed issuers to build or sync an internal security master database.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/b3-com-br/search-companies" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `listing_year` | number | No | List companies that listed in this year instead of searching; cannot be combined with `query`. |
| `page` | number | No | 1-based page number. |
| `page_size` | number | No | Rows per page; B3 returns an empty page above 120. |
| `query` | string | No | Company name or ticker prefix (e.g. `petro`, `PETR`). Omit to enumerate the registry. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "companies": [
    {
      "bdr_type": null,
      "cnpj": "46639922000144",
      "code_cvm": "900049",
      "company_name": "1461 INVESTIMENTOS S.A",
      "issuing_company": "UQMU",
      "listing_date": null,
      "market": null,
      "market_indicator": "99",
      "segment": "Não Classificados",
      "segment_en": "Not Classified",
      "status": "A",
      "trading_name": "1461 INVEST",
      "url": "https://sistemaswebb3-listados.b3.com.br/listedCompaniesPage/main/900049/UQMU/overview?language=pt-br"
    }
  ],
  "country": "BR",
  "listing_year": null,
  "next_page": 2,
  "observed_at_ms": 1798474769046,
  "page": 1,
  "page_size": 20,
  "query": null,
  "source": "b3.com.br",
  "total_pages": 181,
  "total_records": 3603,
  "url": "https://sistemaswebb3-listados.b3.com.br/listedCompaniesPage/?language=pt-br"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `companies[].code_cvm` | The unique regulatory identifier code assigned to the company by the Brazilian Securities and Exchange Commission (CVM). |
| `companies[].issuing_company` | The issuer identifier code on B3, typically matching the initial 4-letter prefix of its traded stock tickers. |
| `companies[].company_name` | The full registered legal corporate name of the company. |
| `companies[].trading_name` | The abbreviated trading name used for display on the exchange. |
| `companies[].cnpj` | The Brazilian corporate taxpayer registration number (CNPJ), without formatting. |
| `companies[].listing_date` | The date the company was listed on the exchange, formatted as YYYY-MM-DD, or null if unrecorded. |
| `companies[].segment_en` | The English-language sector or listing segment classification on B3. |
| `companies[].status` | A single-letter status code indicating the company's registration standing (for example, 'A' for active). |
| `page` | The current 1-based page number of the result set. |
| `total_records` | The total number of companies matching the requested search criteria or year filter. |

### Notes

- You cannot combine `listing_year` with `query`; specify one or neither.
- Results are paginated with `page` (1-based) and `page_size`, which returns empty results if set above 120.
- Omitting both `query` and `listing_year` returns all registered companies across multiple pages.
- Retrieve company identifiers here to query specific operational data using [b3-com-br/company](company.md) or [b3-com-br/company-filings](company-filings.md).
- Data comes from B3 listed companies and indices and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/b3-com-br/search-companies.json`](../../../catalog/models/b3-com-br/search-companies.json) · Store page: https://www.sandbase.ai/model/b3-com-br/search-companies
