# TMX Money Filings API: pricing, parameters and code examples

`money-tmx/filings` · data API · TMX Money · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tmx-money.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=money-tmx%2Ffilings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need financial statements, MD&A, proxy circulars, AIFs, material change reports or news-release filings of a TSX/TSXV issuer.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=money-tmx%2Ffilings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=money-tmx%2Ffilings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "money-tmx/filings", "symbol": "SHOP"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('money-tmx/filings', {'symbol': 'SHOP'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("money-tmx/filings", {
  "symbol": "SHOP"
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
	result, err := c.Run(ctx, "money-tmx/filings", sandbase.Params{
		"symbol": "SHOP",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/money-tmx/filings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `symbol` | string | yes | Symbol as shown on money.tmx.com: TSX/TSXV ticker (SHOP, RY, BAM.A), `:US` for a US listing (SHOP:US), `^` for an index (^TSX), `$` for FX ($CADUSD). Pattern: ^[A-Za-z0-9.^$/:-]{1,24}$.  |
| `to_date` | string |  | YYYY-MM-DD; defaults to today. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `from_date` | string |  | YYYY-MM-DD; defaults to 365 days before `to_date`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API retrieves regulatory filings and continuous disclosure documents for a specified issuer on TSX or TSXV. It returns filing metadata, document categories, filing dates, and direct PDF download links ordered newest first. Requests require a stock symbol and can optionally take date boundaries and a result limit.

### Use cases

- Downloading audited annual financial statements and quarterly MD&A reports for fundamental equity analysis.
- Tracking newly filed material change reports and regulatory press releases for Canadian public companies.
- Accessing management proxy circulars and annual information forms (AIFs) to evaluate corporate governance.
- Archiving official shelf prospectuses and disclosure PDFs for compliance monitoring.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/money-tmx/filings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "SHOP"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `from_date` | string | No | YYYY-MM-DD; defaults to 365 days before `to_date`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Limit. |
| `symbol` | string | Yes | Symbol as shown on money.tmx.com: TSX/TSXV ticker (SHOP, RY, BAM.A), `:US` for a US listing (SHOP:US), `^` for an index (^TSX), `$` for FX ($CADUSD). Pattern: ^[A-Za-z0-9.^$/:-]{1,24}$. |
| `to_date` | string | No | YYYY-MM-DD; defaults to today. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "filings": [
    {
      "category": "News releases",
      "filing_date": "2026-12-01",
      "name": "News release",
      "pdf_url": "https://app.quotemedia.com/data/downloadFiling?webmasterId=101020&ref=6b0ec58a009f7a4cc860cbe4&type=PDFC&symbol=SHOP%3ACA&companyName=Shopify+Inc.+Class+A+Su...",
      "size": null
    }
  ],
  "from_date": "2025-12-28",
  "observed_at_ms": 1798477674112,
  "source_url": "https://money.tmx.com/en/quote/SHOP/financials-filings",
  "symbol": "SHOP",
  "to_date": "2026-12-28"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of filing records returned in the response. |
| `filings[]` | A list of regulatory filings sorted with the newest records first. |
| `filings[].category` | The regulatory classification of the document, such as 'News releases' or 'Shelf prospectus (NI 44-102)', or null if unspecified. |
| `filings[].filing_date` | The date the document was filed, formatted as YYYY-MM-DD. |
| `filings[].name` | The title or document type descriptor assigned to the filing. |
| `filings[].pdf_url` | Direct URL to download the original PDF filing. |
| `filings[].size` | The file size of the document, or null if not reported. |
| `from_date` | The start date of the search window in YYYY-MM-DD format. |
| `to_date` | The end date of the search window in YYYY-MM-DD format. |
| `symbol` | The requested ticker symbol corresponding to the issuer. |

### Notes

- The search window defaults to the past 365 days when `from_date` is omitted, and `to_date` defaults to the current day.
- Dates must strictly follow the `YYYY-MM-DD` format pattern.
- Unrecognized symbols return a `not_found` error; use [money-tmx/search-symbols](search-symbols.md) to verify valid ticker identifiers.
- For news items outside official regulatory filings, see [money-tmx/company-news](company-news.md).
- Data comes from TMX Money and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/money-tmx/filings.json`](../../../catalog/models/money-tmx/filings.json) · Store page: https://www.sandbase.ai/model/money-tmx/filings
