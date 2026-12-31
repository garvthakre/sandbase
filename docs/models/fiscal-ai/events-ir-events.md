# Fiscal.ai IR Events API: pricing, parameters and code examples

`fiscal-ai/events-ir-events` · data API · Fiscal.ai · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fiscal-ai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fiscal-ai%2Fevents-ir-events#inspect)

**Price:** variable (reference: $0.06) · **Modes:** sync

Call to find what exists for a quarter before asking for any of it - the deck, the release, the report, the transcript.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.06)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fiscal-ai%2Fevents-ir-events#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fiscal-ai%2Fevents-ir-events#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fiscal-ai/events-ir-events", "companyKey": "NASDAQ_AAPL"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fiscal-ai/events-ir-events', {'companyKey': 'NASDAQ_AAPL'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fiscal-ai/events-ir-events", {
  "companyKey": "NASDAQ_AAPL"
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
	result, err := c.Run(ctx, "fiscal-ai/events-ir-events", sandbase.Params{
		"companyKey": "NASDAQ_AAPL",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fiscal-ai/events-ir-events` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cik` | string |  | SEC Central Index Key. Use when a company has no ticker, or after a rename.  |
| `figi` | string |  | OpenFIGI identifier of the security. Licensed identifier.  |
| `fscl` | string |  | Fiscal.ai's stable company identifier, the `companyFiscalIdentifier` field. The only identifier that survives a ticker change or a relisting, so prefer it when carrying a company between calls.  |
| `isin` | string |  | ISIN of the security. Licensed identifier.  |
| `cusip` | string |  | CUSIP of the security. Licensed identifier.  |
| `ticker` | string |  | Ticker symbol, for example MSFT. Only unique within an exchange, so pass `exchange` with it.  |
| `exchange` | string |  | Exchange code for `ticker`, for example NASDAQ, or a MIC code for a non-US/CA listing.  |
| `companyKey` | string |  | Exchange and ticker joined by an underscore: `NASDAQ_MSFT` for US and Canadian listings, or MIC code and ticker elsewhere, as in `XWAR_PKN`.  |

## Details

This endpoint returns a catalog of investor relations resources published for a company's earnings events, with one row per asset. It requires a company identifier such as `companyKey`, `fscl`, a `ticker` and `exchange` pair, or standard security numbers like `cik` or `isin`.

### Use cases

- Checking which earnings call audio recordings, press releases, and report files are available before downloading them.
- Grouping quarterly earnings collateral by fiscal year and quarter rather than release date.
- Retrieving direct API download URLs for earnings call audio files.
- Finding the exact SEC accession number or filing document ID tied to an earnings release.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fiscal-ai/events-ir-events" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"companyKey": "NASDAQ_AAPL"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `fscl` | string | No | Fiscal.ai's stable company identifier, the `companyFiscalIdentifier` field. The only identifier that survives a ticker change or a relisting, so prefer it when carrying a company between calls. |
| `companyKey` | string | No | Exchange and ticker joined by an underscore: `NASDAQ_MSFT` for US and Canadian listings, or MIC code and ticker elsewhere, as in `XWAR_PKN`. |
| `ticker` | string | No | Ticker symbol, for example MSFT. Only unique within an exchange, so pass `exchange` with it. |
| `exchange` | string | No | Exchange code for `ticker`, for example NASDAQ, or a MIC code for a non-US/CA listing. |
| `cusip` | string | No | CUSIP of the security. Licensed identifier. |
| `isin` | string | No | ISIN of the security. Licensed identifier. |
| `figi` | string | No | OpenFIGI identifier of the security. Licensed identifier. |
| `cik` | string | No | SEC Central Index Key. Use when a company has no ticker, or after a rename. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
[
  {
    "eventDate": "2026-11-02",
    "eventType": "earnings",
    "fiscalQuarter": 4,
    "fiscalYear": 2026,
    "resourceId": "q4-2026",
    "resourceType": "audio",
    "role": "audio",
    "url": "https://api.fiscal.ai/v1/company/ir-events/audio/q4-2026?companyKey=NASDAQ_AAPL"
  }
]
```

### Response fields

| Field | Meaning |
|---|---|
| `[].eventDate` | The date when the earnings event occurred, formatted as YYYY-MM-DD. |
| `[].eventType` | The classification of the event, such as earnings. |
| `[].fiscalQuarter` | The fiscal quarter corresponding to the earnings event, expressed as an integer from 1 to 4. |
| `[].fiscalYear` | The four-digit fiscal year of the reported earnings period. |
| `[].resourceId` | The unique identifier for the specific resource, such as a filing accession number or audio segment tag. |
| `[].resourceType` | The medium type of the asset, such as audio or document. |
| `[].role` | The functional classification of the asset, such as audio, annual_report, or press_release. |
| `[].url` | The direct endpoint URL used to retrieve the underlying document PDF or audio file. |

### Notes

- Multiple rows belong to the same earnings event if they share the same `fiscalYear` and `fiscalQuarter`; do not group resources solely by `eventDate`.
- Use `fscl` when tracking companies across ticker renames or listing changes, or supply `companyKey` formatted as `EXCHANGE_TICKER`.
- To retrieve written call transcripts rather than raw files, see [fiscal-ai/events-transcript](events-transcript.md), or track forward-looking reporting dates with [fiscal-ai/events-calendar](events-calendar.md).
- Data comes from Fiscal.ai and is returned as the source publishes it.

### Pricing

$0.06 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fiscal-ai/events-ir-events.json`](../../../catalog/models/fiscal-ai/events-ir-events.json) · Store page: https://www.sandbase.ai/model/fiscal-ai/events-ir-events
