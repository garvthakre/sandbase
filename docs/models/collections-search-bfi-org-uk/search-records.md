# BFI Collections Search Records API: pricing, parameters and code examples

`collections-search-bfi-org-uk/search-records` · data API · BFI Collections Search · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bfi-collections-search.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=collections-search-bfi-org-uk%2Fsearch-records#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find BFI catalogue records (films, TV programmes, archive items, books, articles, posters, stills, people) matching field conditions, then follow the prirefs with `get_record`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=collections-search-bfi-org-uk%2Fsearch-records#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=collections-search-bfi-org-uk%2Fsearch-records#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "collections-search-bfi-org-uk/search-records", "conditions": ["[]"], "database": "ChoiceFilmWorks"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('collections-search-bfi-org-uk/search-records', {'conditions': ['[]'], 'database': 'ChoiceFilmWorks'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("collections-search-bfi-org-uk/search-records", {
  "conditions": [
    "[]"
  ],
  "database": "ChoiceFilmWorks"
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
	result, err := c.Run(ctx, "collections-search-bfi-org-uk/search-records", sandbase.Params{
		"conditions": []any{"[]"},
		"database": "ChoiceFilmWorks",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/collections-search-bfi-org-uk/search-records` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based results page. Pass `next_page` from the previous output to continue.  |
| `database` | string | yes | Database (the form's SourceName): ChoiceFilmWorks = Film and Television Works, ChoiceFilmItems = film/video items, People = Persons and Institutions, ChoiceBooks, ChoiceSerials, ChoiceArticles, ChoicePresscuttings,…  |
| `page_size` | number |  | Records per page; the site offers exactly these sizes.  |
| `conditions` | array | yes | Field conditions combined in order with each condition's connective (the first connective is ignored by the site).  |
| `sort_field` | string |  | Sort field from `list_search_fields` sort_options (Search_SortTitle, Search_SortTitleDate, Search_SortName, ...). Default Search_Unsorted (the site's relevance/record order). Pattern: ^Search_[A-Za-z0-9_]{1,60}$.  |
| `sort_direction` | string |  | Sort direction.  |

## Details

Expert search of one BFI Collections Search database (POST /web/search/expert): one to five field conditions (field name from `list_search_fields`, value, right-truncation on by default, and/or/and-not connective), an optional sort field and direction, 10 to 250 records per page and a page number. Returns the result count, the page navigator and the brief rows of the requested page: priref, detail URL, title and the summary lines the site renders (credits, dates, country, work type, 'Part of:' series; activity type for persons) plus the collection badges (Film / Video material, Books, Articles, ...). Page 1 comes from the search POST; later pages re-run the search and read /web/results/{page} in the same session.

### When to use

Find BFI catalogue records (films, TV programmes, archive items, books, articles, posters, stills, people) matching field conditions, then follow the prirefs with `get_record`. Use `list_search_fields` first when unsure which field names a database supports.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/collections-search-bfi-org-uk/search-records" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"conditions": ["[]"], "database": "ChoiceFilmWorks"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `conditions` | array<string> | Yes | Field conditions combined in order with each condition's connective (the first connective is ignored by the site). |
| `database` | string | Yes | Database (the form's SourceName): ChoiceFilmWorks = Film and Television Works, ChoiceFilmItems = film/video items, People = Persons and Institutions, ChoiceBooks, ChoiceSerials, ChoiceArticles, ChoicePresscuttings, ChoiceArchive (scripts, documents, ephemera), ChoicePosters, ChoiceStills, ChoiceSpecialCollections, ChoiceLibrary. |
| `page` | number | No | 1-based results page. Pass `next_page` from the previous output to continue. |
| `page_size` | number | No | Records per page; the site offers exactly these sizes. |
| `sort_direction` | string | No | Sort direction. |
| `sort_field` | string | No | Sort field from `list_search_fields` sort_options (Search_SortTitle, Search_SortTitleDate, Search_SortName, ...). Default Search_Unsorted (the site's relevance/record order). Pattern: ^Search_[A-Za-z0-9_]{1,60}$. |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 2,
  "database": "People",
  "database_label": "Persons and Institutions",
  "next_page": null,
  "observed_at_ms": 1791608339241,
  "page": 1,
  "page_count": 1,
  "page_size": 10,
  "results": [
    {
      "collections": [],
      "detail_url": "https://collections-search.bfi.org.uk/web/Details/People/222439",
      "lines": [
        "Holloway, Stanley"
      ],
      "links": [],
      "position": 1,
      "priref": "222439",
      "title": "Holloway, Stanley"
    }
  ],
  "search_description": "Name = Holloway, Stanley",
  "source_url": "https://collections-search.bfi.org.uk/web/results",
  "total": 2
}
```

### Notes

- Data comes from BFI Collections Search and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/collections-search-bfi-org-uk/search-records.json`](../../../catalog/models/collections-search-bfi-org-uk/search-records.json) · Store page: https://www.sandbase.ai/model/collections-search-bfi-org-uk/search-records
