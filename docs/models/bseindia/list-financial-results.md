# BSE India Financial Result Filings API: pricing, parameters and code examples

`bseindia/list-financial-results` · data API · BSE India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bse-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bseindia%2Flist-financial-results#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Which companies filed quarterly/annual results recently, or the result filings of one company with their quarter ids for get_company_results.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bseindia%2Flist-financial-results#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bseindia%2Flist-financial-results#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bseindia/list-financial-results"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bseindia/list-financial-results', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bseindia/list-financial-results", {});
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
	result, err := c.Run(ctx, "bseindia/list-financial-results", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bseindia/list-financial-results` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `period` | string |  | Result period type (BSE HFQ): quarterly, half_yearly, yearly. Omit for all.  |
| `segment` | string |  | BSE segment; C is equity.  |
| `duration` | string |  | Filing window (BSE FlagDur): today, week (last 1 week), fortnight (15 days), month, quarter (3 months), year, older (beyond 1 year).  |
| `scripcode` | string |  | 6-digit BSE scrip code, e.g. 500325 (Reliance Industries). Get it from search_securities. Pattern: ^[0-9]{6}$.  |

## Details

This API returns financial result filings submitted to BSE over a specified time window, including direct links to published HTML and XBRL documents. It accepts optional filters for filing duration, reporting period type, market segment, and individual 6-digit BSE scrip codes. Each record details filing timestamps, audit status, consolidation nature, and internal quarter identifiers.

### Use cases

- Monitor new earnings filings across all listed companies during quarterly reporting seasons.
- Retrieve filing document URLs and quarter identifiers for a specific company to fetch detailed balance sheets.
- Filter market-wide submissions by period type to identify companies filing annual audited statements.
- Track regulatory compliance and submission timeliness by checking exact ISO filing timestamps.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bseindia/list-financial-results" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `duration` | string | No | Filing window (BSE FlagDur): today, week (last 1 week), fortnight (15 days), month, quarter (3 months), year, older (beyond 1 year). |
| `period` | string | No | Result period type (BSE HFQ): quarterly, half_yearly, yearly. Omit for all. |
| `scripcode` | string | No | 6-digit BSE scrip code, e.g. 500325 (Reliance Industries). Get it from search_securities. Pattern: ^[0-9]{6}$. |
| `segment` | string | No | BSE segment; C is equity. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 64,
  "duration": "week",
  "observed_at_ms": 1798474666487,
  "period": null,
  "results": [
    {
      "audited": "Unaudited",
      "company": "Bhandari Hosiery Exports Ltd",
      "document_url": "https://www.bseindia.com/XBRLFILES/IFIndasDuplicateUploadDocument/Integrated_Finance_Ind_As_512608_28122026065527_IFIndAs.html",
      "filed_at": "2026-12-28T18:55:14",
      "industry": "Textiles",
      "nature": "Standalone",
      "qtrid": "378.00",
      "quarter_code": "SQ2026-2027",
      "scripcode": "512608",
      "security_url": "https://www.bseindia.com/stock-share-price/bhandari-hosiery-exports-ltd/bhandari/512608/"
    }
  ],
  "scripcode": null,
  "segment": "C"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of financial result filings returned in the response. |
| `duration` | Filing window applied to the search query, such as week or month. |
| `observed_at_ms` | Timestamp when the query was processed, in milliseconds since the Unix epoch. |
| `results[].company` | Registered name of the listed company that submitted the filing. |
| `results[].scripcode` | 6-digit BSE security identifier. |
| `results[].qtrid` | BSE internal quarter identifier required to query specific financial result tables. |
| `results[].document_url` | Direct URL to the company's submitted financial results document on BSE. |
| `results[].filed_at` | Timestamp of filing submission in ISO 8601 format. |
| `results[].audited` | Audit status of the reported figures, such as Audited or Unaudited. |
| `results[].nature` | Reporting scope of the statement, indicating whether results are Standalone or Consolidated. |

### Notes

- To target a single company, provide a 6-digit numeric code via the scripcode parameter, which can be resolved using [bseindia/search-securities](search-securities.md).
- Use the returned results[].qtrid value with [bseindia/get-company-results](get-company-results.md) to fetch structured line-item accounting figures.
- Allowed values for duration are today, week, fortnight, month, quarter, year, and older.
- Data comes from BSE India and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bseindia/list-financial-results.json`](../../../catalog/models/bseindia/list-financial-results.json) · Store page: https://www.sandbase.ai/model/bseindia/list-financial-results
