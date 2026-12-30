# Valyu Filings Search API: pricing, parameters and code examples

`valyu/filings-search` · data API · Valyu · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/valyu.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=valyu%2Ffilings-search#inspect)

**Price:** variable (reference: $0.17) · **Modes:** sync

Search the text of US SEC filings (10-K, 10-Q, 8-K and others) in natural language and read the matching passages with links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.17)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=valyu%2Ffilings-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=valyu%2Ffilings-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "valyu/filings-search", "query": "Apple 2024 annual 10-K filing"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('valyu/filings-search', {'query': 'Apple 2024 annual 10-K filing'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("valyu/filings-search", {
  "query": "Apple 2024 annual 10-K filing"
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
	result, err := c.Run(ctx, "valyu/filings-search", sandbase.Params{
		"query": "Apple 2024 annual 10-K filing",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/valyu/filings-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Natural-language search, such as "Apple 2024 annual 10-K filing".  |
| `max_num_results` | number |  | How many results to return, 1 to 7. Default 5. The price is the same for any count.  |

## Details

This API searches the text of US SEC filings (including 10-K, 10-Q, and 8-K forms) using natural language. It returns ranked text passages formatted as markdown alongside filing metadata and direct links to the SEC EDGAR archive. Requests require a natural-language search query and accept an optional result limit.

### Use cases

- Extract risk factor disclosures and operational discussions from recent annual 10-K reports.
- Search quarterly 10-Q filings across specific reporting periods for accounting and auditor notes.
- Monitor material corporate events and leadership updates by querying recent 8-K filings.
- Retrieve direct SEC EDGAR text URLs and accession numbers for automated compliance verification.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/valyu/filings-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Apple 2024 annual 10-K filing"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Natural-language search, such as "Apple 2024 annual 10-K filing". |
| `max_num_results` | number | No | How many results to return, 1 to 7. Default 5. The price is the same for any count. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "query": "Apple 2024 annual 10-K filing",
  "results": [
    {
      "content": "Apple Inc., AAPL, 10-K, 20241101\n\n### introduction\n\nintroduction\n\n### UNITED STATES\n\n\n\n### SECURITIES AND EXCHANGE COMMISSION\n\n\n\n### Washington, D.C. 20549\n\n...",
      "data_type": "unstructured",
      "id": "valyu/valyu-sec-filings:0000320193-24-000123:::result1ab9d909ebf6d0e35a0de058",
      "image_url": null,
      "length": 25000,
      "metadata": {
        "accession_number": "0000320193-24-000123",
        "auditor_name": "Ernst & Young LLP",
        "cik": "0000320193",
        "date": "2024-11-01",
        "filings": [
          {
            "accession_number": "0000320193-24-000123",
            "cik": "0000320193",
            "filing_date": "20241101",
            "form_type": "10-K",
            "source_row": {
              "accession_number": "0000320193-24-000123",
              "auditor_name": "Ernst & Young LLP",
              "chunk_uid": "eea225f2-dc85-51f7-887a-df921ec03ac4",
              "cik": "0000320193",
              "company_name": "Apple Inc.",
              "document_type": "10-K",
              "filing_date": "20241101",
              "fiscal_period_focus": "FY",
              "fiscal_year_focus": "2024",
              "item": "",
              "part": "",
              "period_of_report": "2024-09-28",
              "ticker": "AAPL"
            },
            "source_table": "sec-10k"
          }
        ],
        "fiscal_year_focus": "2024",
        "form_type": "10-K",
        "item": "",
        "name": "Apple Inc.",
        "part": "",
        "section": "",
        "ticker": "AAPL",
        "timestamp": "2026-12-28 16:24"
      },
      "relevance_score": 0.9661807810990217,
      "source": "valyu/valyu-sec-filings",
      "source_type": "report",
      "title": "Apple Inc. (AAPL) 10-K - 2024-11-01",
      "url": "https://www.sec.gov/Archives/edgar/data/320193/000032019324000123/0000320193-24-000123.txt"
    }
  ],
  "results_by_source": {
    "proprietary": 1,
    "web": 0
  },
  "total_characters": 25000
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].content` | Matching text passage extracted from the SEC filing, formatted as markdown and capped at 25,000 characters. |
| `results[].relevance_score` | Floating-point ranking score indicating how well the passage matches the search query. |
| `results[].title` | Title string containing the company name, ticker symbol, form type, and filing date. |
| `results[].url` | Direct URL to the raw filing document hosted on the SEC EDGAR archive. |
| `results[].metadata.cik` | Ten-digit Central Index Key (CIK) assigned by the SEC to identify the filing company. |
| `results[].metadata.accession_number` | Unique SEC-assigned submission identifier for the filing. |
| `results[].metadata.form_type` | The regulatory form code submitted to the SEC, such as 10-K or 10-Q. |
| `results[].metadata.ticker` | Stock ticker symbol associated with the filing entity. |
| `total_characters` | Sum of all characters returned across all result content blocks. |

### Notes

- The `max_num_results` parameter accepts an integer from 1 to 7 and defaults to 5.
- Each returned passage in `content` is truncated to a maximum of 25,000 characters.
- If no documents match the query, the API returns an empty `results` array with `total_characters` set to 0.
- For related equity and market disclosures, see [valyu/stocks-search](stocks-search.md) and [valyu/insider-trades-search](insider-trades-search.md).
- Data comes from Valyu and is returned as the source publishes it.

### Pricing

$0.17 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/valyu/filings-search.json`](../../../catalog/models/valyu/filings-search.json) · Store page: https://www.sandbase.ai/model/valyu/filings-search
