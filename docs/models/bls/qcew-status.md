# BLS labor statistics Qcew Status API: pricing, parameters and code examples

`bls/qcew-status` · data API · BLS labor statistics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bls-labor-statistics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bls%2Fqcew-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before a qcew_list crawl, to learn the newest quarter and annual year and to detect a re-publication (BLS revises prior quarters at every release: the ETag moves) without downloading data.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bls%2Fqcew-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bls%2Fqcew-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bls/qcew-status"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bls/qcew-status', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bls/qcew-status", {});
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
	result, err := c.Run(ctx, "bls/qcew-status", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bls/qcew-status` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `qtr` | string |  | Optional quarter to check: 1-4 or a (annual averages); requires `year`. Pattern: ^([1-4]\|[aA])$.  |
| `year` | string |  | Optional 4-digit year to check; requires `qtr`. Pattern: ^[0-9]{4}$.  |

## Details

This API returns the publication status, release metadata, and available reporting periods for the Bureau of Labor Statistics Quarterly Census of Employment and Wages (QCEW). It provides ETags, modification dates, and byte sizes for the latest quarterly and annual data releases, or for a specific year and quarter if supplied. Requests take optional `year` and `qtr` parameters to inspect a targeted reporting period.

### Use cases

- Detecting data revisions or new QCEW releases by comparing ETags without downloading complete datasets.
- Checking which historical quarters and annual averages are currently published and ready to query.
- Verifying whether a specific future or recent quarter has been published before running a full data extraction.
- Determining the latest published period before initiating bulk download routines via [bls/qcew-list](qcew-list.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bls/qcew-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `qtr` | string | No | Optional quarter to check: 1-4 or a (annual averages); requires `year`. Pattern: ^([1-4]/[aA])$. |
| `year` | string | No | Optional 4-digit year to check; requires `qtr`. Pattern: ^[0-9]{4}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "annual": {
    "etag": "cd81c-6598e1798d6cc",
    "file_url": "https://data.bls.gov/cew/data/api/2025/a/area/US000.csv",
    "last_modified": "Fri, 21 Aug 2026 12:51:16 GMT",
    "prelim": null,
    "publication_id": "2025:a:cd81c-6598e1798d6cc",
    "qtr": "a",
    "size_bytes": 841756,
    "year": "2025"
  },
  "available_periods": [
    {
      "prelim": false,
      "qtr": "1",
      "year": "2021"
    }
  ],
  "observed_at_ms": 1798474743976,
  "periods_etag": "1a3-6608ef8c51710",
  "periods_source_url": "https://data.bls.gov/cew/apps/ref/year_qtr_info.csv",
  "publication_id": "2026:2:de88f-6608f6063dff5",
  "quarter": {
    "etag": "de88f-6608f6063dff5",
    "file_url": "https://data.bls.gov/cew/data/api/2026/2/area/US000.csv",
    "last_modified": "Wed, 18 Nov 2026 16:19:34 GMT",
    "prelim": true,
    "publication_id": "2026:2:de88f-6608f6063dff5",
    "qtr": "2",
    "size_bytes": 911503,
    "year": "2026"
  },
  "retrieved_at": "2026-12-28T16:19:03Z",
  "source_url": "https://data.bls.gov/cew/data/api/2026/2/area/US000.csv"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `annual.publication_id` | Unique version identifier for the annual data release, formatted as `<year>:<qtr>:<etag>`. |
| `annual.size_bytes` | File size in bytes for the national annual average data slice (`US000.csv`). |
| `available_periods[].qtr` | Quarter number ('1' through '4') or 'a' for annual averages indicating a published period. |
| `available_periods[].prelim` | Boolean flag indicating whether the data for the period is preliminary. |
| `quarter.etag` | HTTP ETag header value for the national quarter CSV file, indicating the exact release build. |
| `quarter.last_modified` | HTTP Last-Modified timestamp indicating when the national quarter CSV was published. |
| `publication_id` | Compound publication identifier for the most recent quarterly release in `<year>:<qtr>:<etag>` format. |
| `retrieved_at` | ISO 8601 UTC timestamp recording when the status check was executed. |

### Notes

- Both `year` (4-digit format) and `qtr` ('1'-'4' or 'a') must be provided together if checking a specific reporting period; supplying only one parameter is invalid.
- Targeting an unpublished period returns a `not_found` response with an issue code of `not_published`.
- Use this endpoint before calling data-fetching endpoints like [bls/qcew-get](qcew-get.md) or [bls/qcew-list](qcew-list.md) to confirm whether historical figures were revised.
- Data comes from BLS labor statistics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bls/qcew-status.json`](../../../catalog/models/bls/qcew-status.json) · Store page: https://www.sandbase.ai/model/bls/qcew-status
