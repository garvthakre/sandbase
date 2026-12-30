# NSE India Announcements API: pricing, parameters and code examples

`nseindia/announcements` · data API · NSE India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nse-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nseindia%2Fannouncements#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Filings for a known symbol.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nseindia%2Fannouncements#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nseindia%2Fannouncements#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nseindia/announcements", "symbol": "RELIANCE"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nseindia/announcements', {'symbol': 'RELIANCE'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nseindia/announcements", {
  "symbol": "RELIANCE"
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
	result, err := c.Run(ctx, "nseindia/announcements", sandbase.Params{
		"symbol": "RELIANCE",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nseindia/announcements` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `symbol` | string | yes | NSE ticker symbol, e.g. RELIANCE, TCS, M&M, BAJAJ-AUTO (case-insensitive). Pattern: ^[A-Za-z0-9&\-]+$.  |
| `to_date` | string |  | End date (inclusive). Defaults to today (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `from_date` | string |  | Start date (inclusive). Defaults to 30 days before to_date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API retrieves corporate announcements and regulatory exchange filings for a specific NSE-listed company over a specified date range. It provides announcement details, exchange timestamps, subject classifications, and direct links to attachment PDFs. Requests require an NSE ticker symbol and optionally accept start and end dates.

### Use cases

- Tracking material disclosures, board decisions, and business updates for a portfolio company.
- Automating the collection and download of official disclosure PDF documents.
- Monitoring credit rating revisions, restructuring filings, and subsidiary updates.
- Powering real-time corporate governance monitoring and alert pipelines for Indian equities.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nseindia/announcements" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "RELIANCE"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `from_date` | string | No | Start date (inclusive). Defaults to 30 days before to_date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `symbol` | string | Yes | NSE ticker symbol, e.g. RELIANCE, TCS, M&M, BAJAJ-AUTO (case-insensitive). Pattern: ^[A-Za-z0-9&\-]+$. |
| `to_date` | string | No | End date (inclusive). Defaults to today (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "announcements": [
    {
      "announced_at": "23-Dec-2026 20:40:47",
      "attachment_size": "120.28 KB",
      "attachment_url": "https://nsearchives.nseindia.in/corporate/kavinavora_23122026203937_SE_23122026.pdf",
      "company_name": "Reliance Industries Limited",
      "details": "Pursuant to the inter-se transfer of 78,55,68,919 shares amongst the promoters, Network18 Media & Investments Limited has become a direct subsidiary of the C...",
      "disseminated_at": "23-Dec-2026 20:40:48",
      "has_xbrl": true,
      "industry": "Refineries",
      "isin": "INE002A01018",
      "subject": "General Updates",
      "symbol": "RELIANCE"
    }
  ],
  "count": 8,
  "country": "IN",
  "exchange": "NSE",
  "from_date": "2026-11-28",
  "observed_at_ms": 1798474536916,
  "source_url": "https://www.nseindia.com/companies-listing/corporate-filings-announcements?symbol=RELIANCE",
  "symbol": "RELIANCE",
  "to_date": "2026-12-28"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of announcements returned within the selected date window. |
| `announcements[].subject` | The primary category or topic of the filing, such as General Updates or Credit Rating. |
| `announcements[].details` | A summary or extract of the announcement text provided to the exchange. |
| `announcements[].attachment_url` | The direct URL to the official announcement document or letter in PDF format. |
| `announcements[].attachment_size` | The file size of the PDF attachment, expressed as a string with units (e.g., KB). |
| `announcements[].announced_at` | The timestamp when the filing was submitted, formatted as DD-Mon-YYYY HH:MM:SS. |
| `announcements[].disseminated_at` | The timestamp when the exchange published the announcement, formatted as DD-Mon-YYYY HH:MM:SS. |
| `announcements[].has_xbrl` | Boolean indicating whether an XBRL data file is available for the filing. |

### Notes

- Date parameters `from_date` and `to_date` must follow the `YYYY-MM-DD` format; if omitted, `to_date` defaults to today (UTC) and `from_date` defaults to 30 days prior.
- The maximum span between `from_date` and `to_date` is 366 days per request.
- If no announcements were submitted during the window, `announcements` returns an empty array; passing an invalid or unrecognized ticker results in a `not_found` error.
- For structured dividend, split, and rights event schedules, use [nseindia/corporate-actions](corporate-actions.md).
- Data comes from NSE India and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nseindia/announcements.json`](../../../catalog/models/nseindia/announcements.json) · Store page: https://www.sandbase.ai/model/nseindia/announcements
