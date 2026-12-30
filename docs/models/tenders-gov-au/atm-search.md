# AusTender Atm Search API: pricing, parameters and code examples

`tenders-gov-au/atm-search` · data API · AusTender · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/austender.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tenders-gov-au%2Fatm-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Australian open procurement opportunities using keyword queries with page and sort controls to retrieve current tender notices.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tenders-gov-au%2Fatm-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tenders-gov-au%2Fatm-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tenders-gov-au/atm-search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tenders-gov-au/atm-search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tenders-gov-au/atm-search", {});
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
	result, err := c.Run(ctx, "tenders-gov-au/atm-search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tenders-gov-au/atm-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page of 15 rows; `next_page` in the output gives the next one.  |
| `sort` | string |  | Sort order, mapped to the site's `OrderBy` options. Default: closing soonest first.  |
| `keyword` | string |  | Free-text filter applied by the site to ATM title, id and description (the list page's Keyword field). Omit to list every ATM.  |

## Details

List approaches to market (ATMs) on AusTender's Current ATM List, optionally filtered by keyword, 15 per page. Each row carries the ATM id, title, agency, UNSPSC category name, closing time as shown (ACT local time) and converted to UTC, a description snippet, last-updated time, the notice GUID and its detail URL.

### When to use

Start here to find open procurement opportunities by keyword (e.g. `cleaning`); pass a row's `guid` or `atm_id` to atm_detail for the full notice, contact officer and briefing instructions. Only currently open ATMs are listed (closed ATMs are not exposed by the list); zero rows is a normal answer since only ~100 ATMs are open at any time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tenders-gov-au/atm-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | No | Free-text filter applied by the site to ATM title, id and description (the list page's Keyword field). Omit to list every ATM. |
| `page` | number | No | 1-based page of 15 rows; `next_page` in the output gives the next one. |
| `sort` | string | No | Sort order, mapped to the site's `OrderBy` options. Default: closing soonest first. |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 15,
  "has_next": true,
  "next_page": 2,
  "observed_at_ms": 1790706898058,
  "page": 1,
  "page_size": 15,
  "query": {
    "keyword": null,
    "page": 1,
    "sort": "close_date_asc"
  },
  "records": [
    {
      "agency": "Department of Defence - DSRG",
      "atm_id": "S-EST10798",
      "category": "Building construction and support and maintenance and repair services",
      "close_at_local": "2026-09-30T12:00:00",
      "close_at_text": "30-Sep-2026 12:00 pm",
      "close_at_utc": "2026-09-30T02:00:00Z",
      "close_time_zone": "Australia/Canberra",
      "description_snippet": "Albury Wodonga Military Area Fire Services Building Upgrades",
      "detail_url": "https://www.tenders.gov.au/Atm/Show/0b6ef88c-3366-40eb-b76d-2b7082a80be7",
      "guid": "0b6ef88c-3366-40eb-b76d-2b7082a80be7",
      "last_updated_local": "2026-09-24T12:35:00",
      "last_updated_text": "24-Sep-2026 12:35 pm",
      "notice_kind": "atm",
      "title": "Albury Wodonga Military Area Fire Services Building Upgrades, NSW"
    }
  ],
  "source_url": "https://www.tenders.gov.au/atm?filter=published&Keyword=&Number=&OrderBy=Close+Date+%26+Time+-+Ascending",
  "total_count": 103
}
```

### Notes

- Data comes from AusTender and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tenders-gov-au/atm-search.json`](../../../catalog/models/tenders-gov-au/atm-search.json) · Store page: https://www.sandbase.ai/model/tenders-gov-au/atm-search
