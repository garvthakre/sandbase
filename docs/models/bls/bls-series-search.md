# BLS labor statistics Bls Series Search API: pricing, parameters and code examples

`bls/bls-series-search` · data API · BLS labor statistics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bls-labor-statistics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bls%2Fbls-series-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Free-text series discovery (the site's own Data Finder is reCAPTCHA-gated).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bls%2Fbls-series-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bls%2Fbls-series-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bls/bls-series-search", "query": "unemployment rate women", "survey": "cu"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bls/bls-series-search', {'query': 'unemployment rate women', 'survey': 'cu'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bls/bls-series-search", {
  "query": "unemployment rate women",
  "survey": "cu"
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
	result, err := c.Run(ctx, "bls/bls-series-search", sandbase.Params{
		"query": "unemployment rate women",
		"survey": "cu",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bls/bls-series-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `query` | string | yes | Words that must all appear in the row (series id, title or codes), e.g. `unemployment rate women`, `SA0 U.S. city average`, `LNS14000000`.  |
| `offset` | number |  | Skip this many matches; pass `next_offset` from the previous page.  |
| `survey` | string | yes | 2-letter survey abbreviation whose catalog to search (cu, ln, ce, la, ap, wp, pr, ...). Pattern: ^[A-Za-z]{2}$.  |
| `seasonal` | string |  | Keep only seasonally adjusted (S) or unadjusted (U) series.  |

## Details

This endpoint searches Bureau of Labor Statistics (BLS) survey catalogs to find series identifiers matching text keywords. It requires a two-letter survey code and a search query, with optional parameters for pagination and seasonal adjustment filtering. It returns matching series records, pagination pointers, and total match counts.

### Use cases

- Discover BLS series IDs for specific labor or inflation metrics using descriptive keywords.
- Filter a survey's available series down to only seasonally adjusted or unadjusted series.
- Find series IDs for specific geographic regions or product item codes across a survey catalog.
- Retrieve series identifiers to subsequently pull historical observations using other series endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bls/bls-series-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "unemployment rate women", "survey": "cu"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `offset` | number | No | Skip this many matches; pass `next_offset` from the previous page. |
| `query` | string | Yes | Words that must all appear in the row (series id, title or codes), e.g. `unemployment rate women`, `SA0 U.S. city average`, `LNS14000000`. |
| `seasonal` | string | No | Keep only seasonally adjusted (S) or unadjusted (U) series. |
| `survey` | string | Yes | 2-letter survey abbreviation whose catalog to search (cu, ln, ce, la, ap, wp, pr, ...). Pattern: ^[A-Za-z]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "catalog_url": "https://download.bls.gov/pub/time.series/cu/cu.series",
  "columns": [
    "series_id"
  ],
  "count": 0,
  "next_offset": null,
  "observed_at_ms": 1798474740021,
  "offset": 0,
  "query": "unemployment rate women",
  "results": [],
  "survey": "cu",
  "total_matches": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `catalog_url` | URL pointing to the source flat-file survey catalog searched for the query. |
| `columns[]` | Header column or dimension code name present in the survey's series catalog. |
| `count` | Number of matching series records returned in the current page. |
| `next_offset` | Integer offset to supply in the next request to fetch the subsequent page, or null if on the last page. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the catalog query was processed. |
| `offset` | Zero-based index offset applied to the current page of results. |
| `query` | Original search string evaluated against the series IDs, titles, and dimension codes. |
| `survey` | Two-letter BLS survey abbreviation searched, such as cu or ln. |
| `total_matches` | Total count of series in the survey catalog matching the query criteria. |

### Notes

- Search terms in `query` are whitespace-separated and case-insensitive; every term must be present in the series ID, title, or codes for a row to match.
- Paginate through matching series by passing the `next_offset` value into the `offset` parameter on subsequent requests.
- You can inspect available survey abbreviations using [bls/bls-surveys](bls-surveys.md) before executing a search.
- Surveys with catalogs exceeding 32 MB (such as sm, oe, and en) cannot be parsed and will return an error.
- Data comes from BLS labor statistics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bls/bls-series-search.json`](../../../catalog/models/bls/bls-series-search.json) · Store page: https://www.sandbase.ai/model/bls/bls-series-search
