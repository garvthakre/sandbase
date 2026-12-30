# BFI Collections Search List Search Fields API: pricing, parameters and code examples

`collections-search-bfi-org-uk/list-search-fields` · data API · BFI Collections Search · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bfi-collections-search.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=collections-search-bfi-org-uk%2Flist-search-fields#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before `search_records` on a database whose field names you do not know.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=collections-search-bfi-org-uk%2Flist-search-fields#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=collections-search-bfi-org-uk%2Flist-search-fields#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "collections-search-bfi-org-uk/list-search-fields", "database": "ChoiceFilmWorks"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('collections-search-bfi-org-uk/list-search-fields', {'database': 'ChoiceFilmWorks'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("collections-search-bfi-org-uk/list-search-fields", {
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
	result, err := c.Run(ctx, "collections-search-bfi-org-uk/list-search-fields", sandbase.Params{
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

Same call via the path form: `POST /v1/api/collections-search-bfi-org-uk/list-search-fields` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `database` | string | yes | Database.  |

## Details

This API returns the searchable fields, sorting options, boolean connectives, and permitted page sizes for a specified BFI collections database. It requires a single parameter, `database`, which identifies the collection target. Call this endpoint to discover valid field keys and parameters before submitting search requests.

### Use cases

- Discovering valid field names and labels to build query criteria for a specific collection database.
- Populating dynamic search interface controls with allowed sort options and supported page sizes.
- Checking which logical connectives can be used to join multiple search conditions.
- Validating user-selected search filters against allowed database parameters prior to querying.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/collections-search-bfi-org-uk/list-search-fields" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"database": "ChoiceFilmWorks"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `database` | string | Yes | Database. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "connectives": [
    "And"
  ],
  "database": "ChoiceFilmWorks",
  "fields": [
    {
      "label": "Title - exact",
      "name": "Field_Title_Exact"
    }
  ],
  "observed_at_ms": 1798473818831,
  "page_sizes": [
    10
  ],
  "sort_options": [
    {
      "label": "Unsorted",
      "name": "Search_Unsorted"
    }
  ],
  "source_url": "https://collections-search.bfi.org.uk/web/search/getexpertsearchfields?sourcename=ChoiceFilmWorks"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `database` | The name of the queried database, such as ChoiceFilmWorks. |
| `connectives[]` | String identifier for a supported boolean operator used to chain search rules, such as And or Or. |
| `fields[].name` | The field identifier used as a parameter key in search queries. |
| `fields[].label` | The human-readable label describing what the search field targets. |
| `sort_options[].name` | The parameter value passed to sort search results. |
| `sort_options[].label` | The human-readable display label for the sorting option. |
| `page_sizes[]` | An integer representing an accepted result limit per page. |
| `observed_at_ms` | The timestamp indicating when the field list was recorded, represented as milliseconds since the Unix epoch. |
| `source_url` | The upstream URL providing the search field metadata for the given database. |

### Notes

- The `database` parameter requires an exact database name, such as `ChoiceFilmWorks`.
- Allowed page sizes are restricted to the integer values specified in `page_sizes`.
- Use the discovered field names to query collection items, and inspect retrieved IDs using [collections-search-bfi-org-uk/get-record](get-record.md).
- Data comes from BFI Collections Search and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/collections-search-bfi-org-uk/list-search-fields.json`](../../../catalog/models/collections-search-bfi-org-uk/list-search-fields.json) · Store page: https://www.sandbase.ai/model/collections-search-bfi-org-uk/list-search-fields
