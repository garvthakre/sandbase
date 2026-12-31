# Szukaj w Archiwach Record Search API: pricing, parameters and code examples

`szukajwarchiwach-gov-pl/search` · data API · Szukaj w Archiwach · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/szukaj-w-archiwach.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=szukajwarchiwach-gov-pl%2Fsearch#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Finding records by a person, place or subject: wills, notarial deeds, probate and court files, maps, photographs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=szukajwarchiwach-gov-pl%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=szukajwarchiwach-gov-pl%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "szukajwarchiwach-gov-pl/search", "query": "gazownia miejska"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('szukajwarchiwach-gov-pl/search', {'query': 'gazownia miejska'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("szukajwarchiwach-gov-pl/search", {
  "query": "gazownia miejska"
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
	result, err := c.Run(ctx, "szukajwarchiwach-gov-pl/search", sandbase.Params{
		"query": "gazownia miejska",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/szukajwarchiwach-gov-pl/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Starts at 1. A page past the end is an error. The site can repeat a row on two pages and leave another out, less often with a larger page_size.  |
| `sort` | string |  | default is the site's relevance order.  |
| `query` | string | yes | Words to find in titles, descriptions and index terms, e.g. Kowalski testament. Several words narrow the search. Polish spelling matters; the site does not translate. report a date with words, e.g. 1 maja 1863.  |
| `rights` | array |  | Keep these copyright labels; results match any. Records with public_domain or held_by_archive may be reused. Records with archive_holds_no_rights or restricted may not be copied, changed or passed on. Most records…  |
| `year_to` | number |  | Keep records whose dates begin by this year.  |
| `material` | string |  | Keep one kind of material. civil_registers returns entries of the civil register index.  |
| `page_size` | number |  | Rows per page, default 50.  |
| `year_from` | number |  | Keep records whose dates reach this year or later.  |
| `with_scans` | boolean |  | true keeps only records with scans online.  |
| `archive_ids` | array |  | Keep these archives; results match any. The ids are the first number of a reference, e.g. 11 for Kalisz, and are in archives of an earlier search.  |

## Details

The Szukaj w Archiwach Search API searches descriptions across the Polish State Archives by text queries and archival filters. It requires a text query or filtering parameters like archive IDs, dates, material type, or rights labels. The response returns matching units, fonds, series, or single objects along with metadata, direct portal links, and archive-level match counts on the first page.

### Use cases

- Locate historical court files, probate records, or notarial deeds relating to a specific person or family name.
- Find historical maps, photographs, and architectural plans documenting a specific town or municipality.
- Filter archival collections to records that already have digitized scans accessible online.
- Identify which regional archive branches hold documents matching a given topic or timeframe.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/szukajwarchiwach-gov-pl/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "gazownia miejska"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `archive_ids` | array<number> | No | Keep these archives; results match any. The ids are the first number of a reference, e.g. 11 for Kalisz, and are in archives of an earlier search. |
| `material` | string | No | Keep one kind of material. civil_registers returns entries of the civil register index. |
| `page` | number | No | Starts at 1. A page past the end is an error. The site can repeat a row on two pages and leave another out, less often with a larger page_size. |
| `page_size` | number | No | Rows per page, default 50. |
| `query` | string | Yes | Words to find in titles, descriptions and index terms, e.g. Kowalski testament. Several words narrow the search. Polish spelling matters; the site does not translate. report a date with words, e.g. 1 maja 1863. |
| `rights` | array<string> | No | Keep these copyright labels; results match any. Records with public_domain or held_by_archive may be reused. Records with archive_holds_no_rights or restricted may not be copied, changed or passed on. Most records carry no label and are then left out. |
| `sort` | string | No | default is the site's relevance order. |
| `with_scans` | boolean | No | true keeps only records with scans online. |
| `year_from` | number | No | Keep records whose dates reach this year or later. |
| `year_to` | number | No | Keep records whose dates begin by this year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "archive_ids_not_listed": [],
  "archives": [
    {
      "archive_id": 29,
      "match_count": 359,
      "name": "Archiwum Narodowe w Krakowie"
    }
  ],
  "fuller_index": true,
  "next_page": 2,
  "observed_at_ms": 1798473275947,
  "page": 1,
  "page_size": 50,
  "query": "gazownia miejska",
  "results": [
    {
      "act_type": null,
      "archive": "Archiwum Państwowe w Kaliszu",
      "dates": "1945-1946",
      "denomination": null,
      "description": null,
      "description_cut": false,
      "fonds_id": null,
      "index_terms": [
        "Gazownia miejska"
      ],
      "kind": "unit",
      "object_id": null,
      "reference": "11/19/0/4.8/118",
      "scan_count": 0,
      "series_id": null,
      "thumbnail_url": null,
      "title": "Gazownia miejska",
      "unit_id": 11853557,
      "url": "https://www.szukajwarchiwach.gov.pl/jednostka/-/jednostka/11853557"
    }
  ],
  "total_count": 2187,
  "total_is_capped": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `archives[]` | List of archival institutions holding matching records, populated on page 1. |
| `archives[].archive_id` | Unique numeric identifier for the holding archive, corresponding to the initial prefix of archival references. |
| `archives[].match_count` | Total count of records matching the search query within this specific archive. |
| `results[].unit_id` | Unique identifier for the archival unit, used in detailed lookups. |
| `results[].reference` | Hierarchical archival signature or reference code, such as '11/19/0/4.8/118'. |
| `results[].dates` | Date range or specific year of creation for the archival item in string format. |
| `results[].scan_count` | Total count of digitized page images available online for the record. |
| `results[].url` | Canonical web page URL for viewing the unit directly on the Szukaj w Archiwach portal. |
| `total_count` | Total number of records matching the provided query and filter parameters. |

### Notes

- Text search matches archival descriptions, titles, and index terms rather than OCR on scanned document pages; Polish characters and diacritics matter.
- Pagination is 1-indexed; requesting a page beyond the final available page results in an error.
- If you have an exact archival signature code, query [szukajwarchiwach-gov-pl/find-by-reference](find-by-reference.md), and for vital statistics or parish books use [szukajwarchiwach-gov-pl/search-civil-registers](search-civil-registers.md).
- Data comes from Szukaj w Archiwach and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/szukajwarchiwach-gov-pl/search.json`](../../../catalog/models/szukajwarchiwach-gov-pl/search.json) · Store page: https://www.sandbase.ai/model/szukajwarchiwach-gov-pl/search
