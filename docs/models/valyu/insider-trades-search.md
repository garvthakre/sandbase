# Valyu Insider Trades Search API: pricing, parameters and code examples

`valyu/insider-trades-search` · data API · Valyu · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/valyu.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=valyu%2Finsider-trades-search#inspect)

**Price:** variable (reference: $0.17) · **Modes:** sync

Find reported insider transactions at US-listed companies in natural language.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.17)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=valyu%2Finsider-trades-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=valyu%2Finsider-trades-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "valyu/insider-trades-search", "query": "Apple insider transactions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('valyu/insider-trades-search', {'query': 'Apple insider transactions'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("valyu/insider-trades-search", {
  "query": "Apple insider transactions"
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
	result, err := c.Run(ctx, "valyu/insider-trades-search", sandbase.Params{
		"query": "Apple insider transactions",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/valyu/insider-trades-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Natural-language search, such as "Apple insider transactions".  |
| `max_num_results` | number |  | How many results to return, 1 to 7. Default 5. The price is the same for any count.  |

## Details

The Valyu Insider Trades Search API returns reported insider trade records for US-listed companies ordered by search relevance. It requires a natural-language search query and optionally accepts a maximum number of results to retrieve.

### Use cases

- Track executive share purchases and sales for a specific company or ticker.
- Monitor recent stock dispositions and acquisitions by corporate officers or directors.
- Audit historical insider ownership adjustments across US equities.
- Correlate insider trading activity with corporate news or earnings reports.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/valyu/insider-trades-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Apple insider transactions"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Natural-language search, such as "Apple insider transactions". |
| `max_num_results` | number | No | How many results to return, 1 to 7. Default 5. The price is the same for any count. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "query": "Apple insider transactions",
  "results": [
    {
      "content": [
        {
          "date_reported": "2026-12-22",
          "description": "Sale at price 345.04 per share.",
          "full_name": "NEWSTEAD JENNIFER",
          "is_direct": true,
          "position": "General Counsel",
          "shares": 2480,
          "value": 855699
        }
      ],
      "data_type": "structured",
      "id": "valyu/valyu-insider-transactions-US:AAPL",
      "image_url": null,
      "length": 71840,
      "metadata": {
        "count": null,
        "end_date": null,
        "exchange": "NASDAQ",
        "name": "Apple Inc.",
        "start_date": null,
        "symbol": "AAPL",
        "ticker": "AAPL",
        "timestamp": "2026-12-28 16:24",
        "total_results": 390
      },
      "relevance_score": 0.97,
      "source": "valyu/valyu-insider-transactions-US",
      "source_type": "data",
      "title": "AAPL Insider Transactions",
      "url": "https://platform.valyu.ai/data-sources/valyu/valyu-insider-transactions-US/characteristics"
    }
  ],
  "results_by_source": {
    "proprietary": 1,
    "web": 0
  },
  "total_characters": 71840
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].content[].date_reported` | The date the transaction was filed or reported, formatted as YYYY-MM-DD. |
| `results[].content[].description` | Text describing the transaction details, including transaction price per share. |
| `results[].content[].full_name` | Full name of the reporting corporate insider. |
| `results[].content[].is_direct` | Boolean indicating whether the ownership of the transacted shares is direct. |
| `results[].content[].position` | Corporate role or title held by the insider within the company. |
| `results[].content[].shares` | Total count of shares involved in the transaction. |
| `results[].content[].value` | Total dollar value of the transaction, or null if not applicable. |
| `results[].metadata.ticker` | The stock ticker symbol of the company. |
| `results[].relevance_score` | Numerical score reflecting how closely the record matches the search query. |

### Notes

- The `max_num_results` parameter accepts integers from 1 to 7 and defaults to 5.
- The `query` parameter accepts plain-text strings such as company names or ticker symbols.
- To retrieve related company data or regulatory documents, refer to [valyu/stocks-search](stocks-search.md) and [valyu/filings-search](filings-search.md).
- Data comes from Valyu and is returned as the source publishes it.

### Pricing

$0.17 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/valyu/insider-trades-search.json`](../../../catalog/models/valyu/insider-trades-search.json) · Store page: https://www.sandbase.ai/model/valyu/insider-trades-search
