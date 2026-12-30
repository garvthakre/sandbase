# HUD USER Fair Market Source Status API: pricing, parameters and code examples

`huduser/source-status` · data API · HUD USER Fair Market · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hud-user-fair-market.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=huduser%2Fsource-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before or between records_list runs, to see whether the publication moved; to get the file URL and size as a hand-off.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=huduser%2Fsource-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=huduser%2Fsource-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "huduser/source-status", "dataset": "fmr"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('huduser/source-status', {'dataset': 'fmr'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("huduser/source-status", {
  "dataset": "fmr"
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
	result, err := c.Run(ctx, "huduser/source-status", sandbase.Params{
		"dataset": "fmr",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/huduser/source-status` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dataset` | string | yes | fmr: county/metro Fair Market Rents (FY{YY}_FMRs[_revised].xlsx, 4,764 rows); safmr: Small Area FMRs by ZIP (fy{YYYY}_safmrs[_revised].xlsx / FY{YY}_safmrs.xlsx, ~51,900 rows); fmr_history: FMR_All_1983_{YYYY}.csv…  |
| `fiscal_year` | number |  | Fiscal year. fmr/safmr: 2018 or later (the file published for that year, the newest `_revised` file winning); income_limits: 2020 or later; fmr_history: the year column group to unpivot (FY1983 onwards; default the…  |

## Details

This API checks the availability, current URL, and metadata of a specific HUD USER bulk dataset file for a given fiscal year. It accepts a dataset identifier and an optional fiscal year, returning the resolved publication file URL, publication ID, file size, and HTTP check results for candidate file paths.

### Use cases

- Verify whether a dataset file or revision has been updated before triggering data syncs with [huduser/records-list](records-list.md).
- Obtain the direct file download URL and file size in bytes for bulk data pipelines.
- Monitor HTTP status codes across potential standard and revised file paths for a given fiscal year.
- Track publication version identifiers using the dataset ETag and Last-Modified headers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/huduser/source-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset": "fmr"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataset` | string | Yes | fmr: county/metro Fair Market Rents (FY{YY}_FMRs[_revised].xlsx, 4,764 rows); safmr: Small Area FMRs by ZIP (fy{YYYY}_safmrs[_revised].xlsx / FY{YY}_safmrs.xlsx, ~51,900 rows); fmr_history: FMR_All_1983_{YYYY}.csv unpivoted to one record per area and fiscal year (segment key: fiscal_year); income_limits: Section 8 income limits (il/il{YY}/Section8-FY{YY}.xlsx, 4,764 rows). |
| `fiscal_year` | number | No | Fiscal year. fmr/safmr: 2018 or later (the file published for that year, the newest `_revised` file winning); income_limits: 2020 or later; fmr_history: the year column group to unpivot (FY1983 onwards; default the newest year in the file). Omitted: the current publication. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "candidates": [
    {
      "etag": "257195c16735dd1:0",
      "last_modified": "Wed, 26 Aug 2026 14:32:43 GMT",
      "published_at": "2026-08-26T14:32:43Z",
      "size_bytes": 375708,
      "status": 200,
      "url": "https://www.huduser.gov/portal/datasets/fmr/fmr2027/FY27_FMRs.xlsx"
    }
  ],
  "changes_supported": false,
  "content_hash": "257195c16735dd1:0",
  "dataset": "fmr",
  "file_fiscal_year": 2027,
  "file_url": "https://www.huduser.gov/portal/datasets/fmr/fmr2027/FY27_FMRs.xlsx",
  "fiscal_year": 2027,
  "hash_source": "etag",
  "index_url": "https://www.huduser.gov/portal/datasets/fmr.html",
  "last_modified": "Wed, 26 Aug 2026 14:32:43 GMT",
  "observed_at_ms": 1798473385092,
  "publication_id": "fmr:2027:257195c16735dd1:0",
  "published_at": "2026-08-26T14:32:43Z",
  "record_count": null,
  "size_bytes": 375708,
  "source_url": "https://www.huduser.gov/portal/datasets/fmr/fmr2027/FY27_FMRs.xlsx"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `publication_id` | Unique publication identifier formatted as dataset, fiscal year, and ETag. |
| `file_url` | Direct URL to the active file, preferring revised workbooks if present. |
| `fiscal_year` | The fiscal year evaluated for the dataset as an integer. |
| `size_bytes` | Total size of the active dataset file in bytes. |
| `published_at` | Timestamp indicating when the active file was last modified, formatted as an ISO 8601 UTC string. |
| `candidates[].url` | The specific candidate URL evaluated during the file lookup. |
| `candidates[].status` | HTTP status code returned when probing the candidate URL (such as 200 or 404). |
| `candidates[].etag` | HTTP ETag header value returned by the candidate URL, or null if the file was not found. |

### Notes

- Valid `dataset` values are `fmr`, `safmr`, `fmr_history`, and `income_limits`.
- If `fiscal_year` is omitted, the API checks the latest publication available for the dataset.
- Use this status check before running [huduser/records-list](records-list.md) to determine if your downstream cache is out of date.
- Data comes from HUD USER Fair Market and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/huduser/source-status.json`](../../../catalog/models/huduser/source-status.json) · Store page: https://www.sandbase.ai/model/huduser/source-status
