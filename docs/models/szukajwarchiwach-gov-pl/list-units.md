# Szukaj w Archiwach Fonds Units API: pricing, parameters and code examples

`szukajwarchiwach-gov-pl/list-units` · data API · Szukaj w Archiwach · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/szukaj-w-archiwach.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=szukajwarchiwach-gov-pl%2Flist-units#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Going through a fonds: every register of a parish, or the files of an office for given years.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=szukajwarchiwach-gov-pl%2Flist-units#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=szukajwarchiwach-gov-pl%2Flist-units#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "szukajwarchiwach-gov-pl/list-units", "fonds_id": 95482}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('szukajwarchiwach-gov-pl/list-units', {'fonds_id': 95482})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("szukajwarchiwach-gov-pl/list-units", {
  "fonds_id": 95482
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
	result, err := c.Run(ctx, "szukajwarchiwach-gov-pl/list-units", sandbase.Params{
		"fonds_id": 95482,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/szukajwarchiwach-gov-pl/list-units` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Starts at 1. A page past the end is an error.  |
| `year_to` | number |  | Keep units whose dates begin by this year.  |
| `fonds_id` | number |  | Give fonds_id or series_id, not both.  |
| `page_size` | number |  | Rows per page, default 50.  |
| `series_id` | number |  | From fonds.  |
| `year_from` | number |  | Keep units whose dates reach this year or later.  |
| `title_contains` | string |  | Part of the title, e.g. urodz for births.  |
| `reference_contains` | string |  | Part of the reference; 11/739/0/1/2 also finds 11/739/0/1/20. For one exact unit use find_by_reference.  |

## Details

This API lists archival units such as files, volumes, and registers belonging to a specific fonds or series. It requires either a `fonds_id` or a `series_id` and supports optional filters for title keywords, reference substrings, and date ranges. Responses include unit identifiers, references, titles, date spans, scan counts, and pagination details.

### Use cases

- Enumerate all parish civil status registers within a known church fonds.
- Locate administrative case files covering specific years within an office collection.
- Filter register volumes in a fonds by title keyword, such as isolating birth records using 'urodz'.
- Identify digitized units within a fonds by checking which records have available scans.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/szukajwarchiwach-gov-pl/list-units" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"fonds_id": 95482}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `fonds_id` | number | No | Give fonds_id or series_id, not both. |
| `page` | number | No | Starts at 1. A page past the end is an error. |
| `page_size` | number | No | Rows per page, default 50. |
| `reference_contains` | string | No | Part of the reference; 11/739/0/1/2 also finds 11/739/0/1/20. For one exact unit use find_by_reference. |
| `series_id` | number | No | From fonds. |
| `title_contains` | string | No | Part of the title, e.g. urodz for births. |
| `year_from` | number | No | Keep units whose dates reach this year or later. |
| `year_to` | number | No | Keep units whose dates begin by this year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "archive": {
    "name": "Archiwum Państwowe w Kaliszu",
    "url": "https://www.szukajwarchiwach.gov.pl/web/archiwum-panstwowe-w-kaliszu"
  },
  "fonds_id": 95482,
  "name": "Akta stanu cywilnego Parafii Ewangelicko-Augsburskiej w Prażuchach",
  "next_page": 2,
  "observed_at_ms": 1798476614447,
  "page": 1,
  "page_size": 50,
  "reference": "11/739/0",
  "series_id": null,
  "total_count": 103,
  "units": [
    {
      "dates": "1809-1858",
      "reference": "11/739/0/1/1",
      "scan_count": 50,
      "title": "Skorowidz aktów stanu cywilnego urodzeń",
      "unit_id": 29561198,
      "url": "https://www.szukajwarchiwach.gov.pl/jednostka/-/jednostka/29561198"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `archive.name` | Full name of the archival institution holding the collection. |
| `fonds_id` | Numeric identifier of the parent fonds, or null if queried by series. |
| `total_count` | Total number of units matching the query across all pages. |
| `next_page` | Page number for the next set of results, or null if on the final page. |
| `units[].unit_id` | Unique integer identifier for the individual archival unit. |
| `units[].reference` | Standardized archival call number or reference code for the unit. |
| `units[].title` | Descriptive title or contents label of the archival unit. |
| `units[].dates` | Date or range of years covered by the unit as a text string. |
| `units[].scan_count` | Total number of digitized scan images available for the unit. |

### Notes

- You must specify either `fonds_id` or `series_id`, but never both in the same request.
- Results are paginated with `page` starting at 1; requesting a page number beyond the total results will return an error.
- If you know the exact unit call number rather than a prefix, use [szukajwarchiwach-gov-pl/find-by-reference](find-by-reference.md) instead.
- To retrieve parent collection IDs prior to calling this endpoint, query [szukajwarchiwach-gov-pl/search](search.md) or [szukajwarchiwach-gov-pl/search-civil-registers](search-civil-registers.md).
- Data comes from Szukaj w Archiwach and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/szukajwarchiwach-gov-pl/list-units.json`](../../../catalog/models/szukajwarchiwach-gov-pl/list-units.json) · Store page: https://www.sandbase.ai/model/szukajwarchiwach-gov-pl/list-units
